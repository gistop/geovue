<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { Map, View } from 'ol';
import TileLayer from 'ol/layer/Tile';
import XYZ from 'ol/source/XYZ';
import { fromLonLat } from 'ol/proj';
import 'ol/ol.css';

defineOptions({ name: 'TestPage' });

// 天地图 API Key
const TIANDITU_KEY = 'd042a6421f43987b40bb0ab8822f5495';

const mapRef = ref<HTMLDivElement | null>(null);
let map: Map | null = null;

onMounted(() => {
  if (!mapRef.value) return;

  // 创建天地图影像底图图层
  const imgLayer = new TileLayer({
    source: new XYZ({
      url: `https://t{0-7}.tianditu.gov.cn/DataServer?T=img_w&x={x}&y={y}&l={z}&tk=${TIANDITU_KEY}`,
      crossOrigin: 'anonymous'
    })
  });

  // 创建天地图影像注记图层
  const imgLabelLayer = new TileLayer({
    source: new XYZ({
      url: `https://t{0-7}.tianditu.gov.cn/DataServer?T=cia_w&x={x}&y={y}&l={z}&tk=${TIANDITU_KEY}`,
      crossOrigin: 'anonymous'
    })
  });

  // 创建地图实例
  // 注意：天地图瓦片使用 EPSG:3857 (Web Mercator) 投影，需要转换坐标
  map = new Map({
    target: mapRef.value,
    layers: [imgLayer, imgLabelLayer],
    view: new View({
      center: fromLonLat([116.407526, 39.90403]), // 北京天安门坐标，转换为 Web Mercator
      zoom: 12
    })
  });
});

onUnmounted(() => {
  if (map) {
    map.setTarget(undefined);
    map = null;
  }
});
</script>

<template>
  <div ref="mapRef" class="size-full"></div>
</template>

<style scoped>
/* 确保地图容器占满整个页面 */
:deep(.ol-viewport) {
  width: 100%;
  height: 100%;
}
</style>
