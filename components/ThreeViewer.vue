<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader";
import { DRACOLoader } from "three/examples/jsm/loaders/DRACOLoader";

const props = defineProps<{ src: string }>();

const container = ref<HTMLElement>();
let renderer: THREE.WebGLRenderer;
let scene: THREE.Scene;
let camera: THREE.PerspectiveCamera;
let controls: OrbitControls;
let raf: number;
let model: THREE.Group | null = null;
let clock: THREE.Clock;

onMounted(() => {
    const parent = container.value!.parentElement!;
    const w = parent.clientWidth || 400;
    const h = parent.clientHeight || 300;

    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setPixelRatio(window.devicePixelRatio);
    renderer.setSize(w, h);
    container.value!.appendChild(renderer.domElement);

    scene = new THREE.Scene();
    camera = new THREE.PerspectiveCamera(45, w / h, 0.1, 1000);

    const light = new THREE.DirectionalLight(0xffffff, 1.5);
    light.position.set(5, 5, 5);
    scene.add(light);
    scene.add(new THREE.AmbientLight(0xffffff, 0.5));

    const dracoLoader = new DRACOLoader();
    dracoLoader.setDecoderPath("/draco/");

    const gltfLoader = new GLTFLoader();
    gltfLoader.setDRACOLoader(dracoLoader);

    gltfLoader.load(props.src, (gltf) => {
        const box = new THREE.Box3().setFromObject(gltf.scene);
        const center = box.getCenter(new THREE.Vector3());
        const size = box.getSize(new THREE.Vector3()).length();

        gltf.scene.position.sub(center);
        model = gltf.scene;
        scene.add(model);

        camera.position.set(size * 0.6, size * 0.4, size * 0.6);
        camera.lookAt(0, 0, 0);
        controls.target.set(0, 0, 0);
        controls.update();
    });

    controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;

    clock = new THREE.Clock();

    const animate = () => {
        raf = requestAnimationFrame(animate);
        const t = clock.getElapsedTime();
        if (model) {
            const flick = 1 - Math.exp(-t * 1.5);
            model.rotation.y = flick * Math.PI * 1.5 + t * 0.3;
            model.rotation.x = 0.25;
            model.rotation.z = Math.exp(-t * 2) * Math.sin(t * 8) * 0.1;
        }
        controls.update();
        renderer.render(scene, camera);
    };
    animate();
});

onBeforeUnmount(() => {
    cancelAnimationFrame(raf);
    controls.dispose();
    renderer.dispose();
});
</script>

<template>
    <div ref="container" class="w-full h-full" />
</template>
