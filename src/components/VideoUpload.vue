<template>
  <div class="upload-container">
    <h2>Video Upload</h2>

    <input type="file" accept="video/*" @change="onFileSelected" />

    <button
      :disabled="!file || uploading"
      @click="uploadVideo"
    >
      {{ uploading ? "Uploading..." : "Upload" }}
    </button>

    <p v-if="uploading">
      Progress: %{{ progress }}
    </p>

    <p v-if="videoId">
      Video ID: {{ videoId }}
    </p>
  </div>
  
<div style="display: flex; flex-direction: column;">
      <li v-for="video in videos" :key="video.id">
        <strong>{{ video.originalFileName }}</strong>

        <span v-if="video.status === 'Uploading'"> ⏳ Uploading</span>
        <span v-else-if="video.status === 'Completed'"> ✅ Completed</span>
        <span v-else> ❌ Failed</span>
      </li>
</div>
</template>

<script setup lang="ts">
import { onMounted, ref } from "vue"
import axios from "axios"

// --------------------
// TYPES
// --------------------
interface InitUploadResponse {
  videoId: string
  chunkSize: number
}
 interface VideoDto {
  id: string
  originalFileName: string
  status: 'Uploading' | 'Completed' | 'Failed'
  createdAt: string
}
const api = axios.create({
  baseURL: 'https://localhost:44393/api', // backend url
  timeout: 10000
})

// --------------------
// STATE
// --------------------
const file = ref<File | null>(null)
const uploading = ref<boolean>(false)
const progress = ref<number>(0)
const videoId = ref<string | null>(null)

const CHUNK_SIZE = 5 * 1024 * 1024 // 5MB

// --------------------
// METHODS
// --------------------
function onFileSelected(event: Event): void {
  const target = event.target as HTMLInputElement
  if (target.files && target.files.length > 0) {

    file.value = target.files[0]??null
  }
}
const videos = ref<VideoDto[]>([])
 const VideoService = {
  async getAll(): Promise<VideoDto[]> {
    const { data } = await api.get<VideoDto[]>('/videos/GetList')
    return data
  }
}

onMounted(async () => {

  try {
    videos.value = await VideoService.getAll()
  } catch (e) {

  } finally {

  }
})
async function uploadVideo(): Promise<void> {
  if (!file.value) return

  uploading.value = true
  progress.value = 0

  try {
    // 1️⃣ INIT
    const initRes = await axios.post<InitUploadResponse>(
      "https://localhost:44393/api/videos/upload/init",
      {
        fileName: file.value.name
      }
    )

    videoId.value = initRes.data.videoId

    const totalChunks = Math.ceil(
      file.value.size / CHUNK_SIZE
    )

    // 2️⃣ CHUNK UPLOAD
    for (let i = 0; i < totalChunks; i++) {
      const start = i * CHUNK_SIZE
      const end = Math.min(start + CHUNK_SIZE, file.value.size)

      const chunk = file.value.slice(start, end)

      const formData = new FormData()
      formData.append("videoId", videoId.value??"")
      formData.append("chunkIndex", i.toString())
      formData.append("chunk", chunk)

      await axios.post(
        "https://localhost:44393/api/videos/upload/chunk",
        formData
      )

      progress.value = Math.round(
        ((i + 1) / totalChunks) * 100
      )
    }

    // 3️⃣ COMPLETE
    await axios.post(
      `https://localhost:44393/api/videos/upload/complete`,
      null,
      {
        params: { videoId: videoId.value }
      }
    )

    alert("Upload tamamlandı 🎉")
  }
  catch (error) {
    console.error(error)
    alert("Upload sırasında hata oluştu")
  }
  finally {
    uploading.value = false
  }
}
</script>

<style scoped>
.upload-container {
  padding: 20px;
  max-width: 420px;
}
button {
  margin-top: 10px;
}
</style>
