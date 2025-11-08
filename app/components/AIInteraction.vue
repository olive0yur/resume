<template>
  <div class="space-y-4">
    <UCard>
      <template #header>
        <h3 class="text-lg font-semibold">Job Description (JD)</h3>
      </template>

      <div class="space-y-4">
        <!-- AI 输入框 -->
        <UFormGroup label="与 AI 对话" name="aiInput" help="描述你的简历需求,AI 将帮助你生成专业的简历内容">
          <UTextarea
            v-model="aiInput"
            placeholder="例如:我是一名有5年经验的前端开发工程师,擅长Vue.js和React,参与过多个大型项目..."
            :rows="10"
            size="lg"
            class="w-full mb-4"
          />
        </UFormGroup>

        <!-- 类别选择器 -->
        <CategorySelector
          v-model:industry="categories.industry"
          v-model:profession="categories.profession"
          v-model:experience="categories.experience"
          v-model:level="categories.level"
        />

        <!-- 操作按钮 -->
        <div class="flex gap-3">
          <UButton
            color="primary"
            variant="outline"
            size="lg"
            icon="i-lucide-upload"
            :loading="isUploading"
            @click="handleUploadJD"
          >
            上传 JD 文件
          </UButton>

          <UButton
            color="primary"
            size="lg"
            icon="i-lucide-sparkles"
            :loading="isAnalyzing"
            :disabled="!aiInput && !uploadedFile"
            @click="handleAnalyzeJD"
          >
            分析 JD
          </UButton>
        </div>

        <!-- 文件上传提示 -->
        <div v-if="uploadedFile" class="flex items-center gap-2 text-sm text-gray-600">
          <UIcon name="i-lucide-file-check" class="w-4 h-4" />
          <span>已上传: {{ uploadedFile.name }}</span>
          <UButton
            color="gray"
            variant="ghost"
            size="xs"
            icon="i-lucide-x"
            @click="clearUploadedFile"
          />
        </div>
      </div>
    </UCard>

    <!-- 隐藏的文件上传输入 -->
    <input
      ref="fileInputRef"
      type="file"
      accept=".pdf,.doc,.docx,.txt"
      class="hidden"
      @change="handleFileChange"
    >
  </div>
</template>

<script setup lang="ts">
const aiInput = defineModel<string>('aiInput')
const categories = defineModel<{
  industry?: string
  profession?: string
  experience?: string
  level?: string
}>('categories', { default: () => ({}) })

const emit = defineEmits<{
  upload: [file: File]
  analyze: [data: { input: string; file?: File; categories: any }]
}>()

const isUploading = ref(false)
const isAnalyzing = ref(false)
const uploadedFile = ref<File | null>(null)
const fileInputRef = ref<HTMLInputElement | null>(null)

const handleUploadJD = () => {
  fileInputRef.value?.click()
}

const handleFileChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    uploadedFile.value = file
    emit('upload', file)
    // 重置input以便可以重新选择同一个文件
    if (target) {
      target.value = ''
    }
  }
}

const clearUploadedFile = () => {
  uploadedFile.value = null
}

const handleAnalyzeJD = () => {
  isAnalyzing.value = true
  emit('analyze', {
    input: aiInput.value || '',
    file: uploadedFile.value || undefined,
    categories: categories.value,
  })
  // 实际应用中这里应该等待API响应后再设置为false
  setTimeout(() => {
    isAnalyzing.value = false
  }, 2000)
}
</script>

