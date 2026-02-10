<template>
  <div class="video-wrapper">
    <video
      ref="videoRef"
      controls
      playsinline
      preload="metadata"
      class="video"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import Hls from 'hls.js'

const videoRef = ref<HTMLVideoElement | null>(null)

const videoUrl =
  'https://localhost:44393/streams/1b5b2d54-3349-4a30-aef1-287445714436/index.m3u8'

let hls: Hls | null = null

onMounted(() => {
  if (!videoRef.value) return

  // Chrome / Edge / Firefox
  if (Hls.isSupported()) {
    hls = new Hls({
      enableWorker: true,
      lowLatencyMode: false,
      backBufferLength: 90
    })

    hls.loadSource(videoUrl)
    hls.attachMedia(videoRef.value)

    // 🧪 DEBUG (çok işe yarar)
    hls.on(Hls.Events.MANIFEST_PARSED, () => {
      console.log('HLS manifest yüklendi')
    })

    hls.on(Hls.Events.ERROR, (_, data) => {
      console.error('HLS ERROR', data)
    })
  }
  // Safari (native HLS)
  else if (videoRef.value.canPlayType('application/vnd.apple.mpegurl')) {
    videoRef.value.src = videoUrl
  }
  else {
    console.error('HLS desteklenmiyor')
  }
})

onBeforeUnmount(() => {
  if (hls) {
    hls.destroy()
    hls = null
  }
})
</script>

<style scoped>
.video-wrapper {
  max-width: 960px;
  margin: 40px auto;
}

.video {
  width: 100%;
  border-radius: 14px;
  background-color: black;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
}
</style>
