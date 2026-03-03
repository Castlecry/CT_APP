<template>
	<view class="model-viewer-container">
		<view 
			class="webgl-canvas" 
			:prop="modelPath" 
			:change:prop="renderjs.onModelPathChange"
			:id="canvasId"
		></view>
		<view class="loading-mask" v-if="loading">
			<text class="loading-text">模型加载中...</text>
		</view>
	</view>
</template>

<script>
export default {
	name: 'ModelViewer',
	props: {
		modelPath: {
			type: String,
			default: '/static/models/model.glb'
		},
		canvasId: {
			type: String,
			default: 'webgl-canvas'
		}
	},
	data() {
		return {
			loading: true
		}
	},
	methods: {
		onModelLoaded() {
			this.loading = false
		},
		onModelError(error) {
			this.loading = false
			console.error('模型加载失败:', error)
		}
	}
}
</script>

<script module="renderjs" lang="renderjs">
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';

export default {
	data() {
		return {
			scene: null,
			camera: null,
			renderer: null,
			controls: null,
			model: null,
			animationFrameId: null,
			container: null
		}
	},
	mounted() {
		this.initWebGL();
		window.addEventListener('resize', this.onWindowResize);
	},
	beforeDestroy() {
		this.dispose();
		window.removeEventListener('resize', this.onWindowResize);
	},
	methods: {
		initWebGL() {
			const container = document.getElementById(this.$props.canvasId || 'webgl-canvas');
			if (!container) {
				console.error('Canvas container not found');
				return;
			}
			this.container = container;
			
			const width = container.clientWidth;
			const height = container.clientHeight;

			this.scene = new THREE.Scene();
			this.scene.background = new THREE.Color(0x1a1a2e);

			this.camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 1000);
			this.camera.position.set(0, 2, 5);

			const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
			this.scene.add(ambientLight);

			const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
			directionalLight.position.set(5, 10, 7.5);
			directionalLight.castShadow = true;
			directionalLight.shadow.mapSize.width = 2048;
			directionalLight.shadow.mapSize.height = 2048;
			this.scene.add(directionalLight);

			const directionalLight2 = new THREE.DirectionalLight(0xffffff, 0.5);
			directionalLight2.position.set(-5, 5, -5);
			this.scene.add(directionalLight2);

			this.renderer = new THREE.WebGLRenderer({ 
				antialias: true,
				alpha: true
			});
			this.renderer.setSize(width, height);
			this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
			this.renderer.shadowMap.enabled = true;
			this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
			this.renderer.outputColorSpace = THREE.SRGBColorSpace;
			this.renderer.toneMapping = THREE.ACESFilmicToneMapping;
			this.renderer.toneMappingExposure = 1;
			container.appendChild(this.renderer.domElement);

			this.controls = new OrbitControls(this.camera, this.renderer.domElement);
			this.controls.enableDamping = true;
			this.controls.dampingFactor = 0.05;
			this.controls.screenSpacePanning = false;
			this.controls.minDistance = 1;
			this.controls.maxDistance = 50;
			this.controls.maxPolarAngle = Math.PI;
			this.controls.target.set(0, 0, 0);

			this.loadModel(this.$props.modelPath);
			this.animate();
		},

		loadModel(path) {
			const loader = new GLTFLoader();
			
			loader.load(
				path,
				(gltf) => {
					this.model = gltf.scene;
					
					const box = new THREE.Box3().setFromObject(this.model);
					const size = box.getSize(new THREE.Vector3());
					const center = box.getCenter(new THREE.Vector3());
					
					const maxDim = Math.max(size.x, size.y, size.z);
					const scale = 2 / maxDim;
					this.model.scale.setScalar(scale);
					
					this.model.position.sub(center.multiplyScalar(scale));
					this.model.position.y = 0;

					this.model.traverse((child) => {
						if (child.isMesh) {
							child.castShadow = true;
							child.receiveShadow = true;
						}
					});

					this.scene.add(this.model);
					
					this.camera.position.set(0, 2, 5);
					this.controls.target.set(0, 0, 0);
					this.controls.update();

					this.$ownerInstance.callMethod('onModelLoaded');
				},
				(xhr) => {
					const percent = (xhr.loaded / xhr.total * 100).toFixed(0);
					console.log(`模型加载进度: ${percent}%`);
				},
				(error) => {
					console.error('模型加载错误:', error);
					this.$ownerInstance.callMethod('onModelError', error);
				}
			);
		},

		onModelPathChange(newValue, oldValue) {
			if (newValue && newValue !== oldValue) {
				if (this.model) {
					this.scene.remove(this.model);
					this.model.traverse((child) => {
						if (child.isMesh) {
							child.geometry.dispose();
							if (child.material.map) child.material.map.dispose();
							child.material.dispose();
						}
					});
					this.model = null;
				}
				this.loadModel(newValue);
			}
		},

		onWindowResize() {
			if (!this.container || !this.camera || !this.renderer) return;
			
			const width = this.container.clientWidth;
			const height = this.container.clientHeight;
			
			this.camera.aspect = width / height;
			this.camera.updateProjectionMatrix();
			this.renderer.setSize(width, height);
		},

		animate() {
			this.animationFrameId = requestAnimationFrame(this.animate);
			
			if (this.controls) {
				this.controls.update();
			}
			
			if (this.renderer && this.scene && this.camera) {
				this.renderer.render(this.scene, this.camera);
			}
		},

		dispose() {
			if (this.animationFrameId) {
				cancelAnimationFrame(this.animationFrameId);
			}
			
			if (this.model) {
				this.scene.remove(this.model);
				this.model.traverse((child) => {
					if (child.isMesh) {
						child.geometry.dispose();
						if (child.material.map) child.material.map.dispose();
						child.material.dispose();
					}
				});
			}
			
			if (this.controls) {
				this.controls.dispose();
			}
			
			if (this.renderer) {
				this.renderer.dispose();
				if (this.renderer.domElement && this.renderer.domElement.parentNode) {
					this.renderer.domElement.parentNode.removeChild(this.renderer.domElement);
				}
			}
			
			this.scene = null;
			this.camera = null;
			this.renderer = null;
			this.controls = null;
			this.model = null;
		}
	}
}
</script>

<style scoped>
.model-viewer-container {
	width: 100%;
	height: 100%;
	position: relative;
	overflow: hidden;
}

.webgl-canvas {
	width: 100%;
	height: 100%;
	touch-action: none;
}

.loading-mask {
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	display: flex;
	justify-content: center;
	align-items: center;
	background-color: rgba(26, 26, 46, 0.9);
	z-index: 10;
}

.loading-text {
	color: #ffffff;
	font-size: 16px;
}
</style>
