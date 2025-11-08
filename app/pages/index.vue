<template>
  <div class="container mx-auto px-4 py-8 max-w-7xl">
    <div class="space-y-8">
      <!-- AI 交互区域 -->
      <AIInteraction
        v-model:ai-input="aiInput"
        v-model:categories="categories"
        @upload="handleFileUpload"
        @analyze="handleAnalyze"
      />

      <!-- 简历编辑区域 -->
      <ResumeEditor
        v-model:pdf-url="pdfUrl"
        v-model:sections="resumeSections"
        @section-update="handleSectionUpdate"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
interface ResumeSection {
  title: string
  content: string
  rows?: number
}

const aiInput = ref(`职位描述:

我们正在寻找一位经验丰富的高级前端工程师加入我们的技术团队。

岗位职责:
- 负责公司核心产品的前端架构设计和开发
- 使用 Vue.js/React 等现代前端框架构建高性能 Web 应用
- 与产品经理、设计师和后端工程师紧密协作,确保产品质量
- 优化前端性能,提升用户体验
- 参与技术方案评审,推动团队技术创新

任职要求:
- 5年以上前端开发经验,计算机相关专业本科及以上学历
- 精通 JavaScript/TypeScript,熟练掌握 Vue.js 或 React 框架
- 熟悉前端工程化工具,如 Webpack、Vite 等
- 有大型项目架构经验,能够独立完成技术方案设计
- 具备良好的代码规范意识和团队协作能力
- 有移动端开发经验者优先

薪资待遇: 25K-40K`)

const categories = ref({
  industry: '互联网/IT',
  profession: '软件开发',
  experience: '5-10年',
  level: '高级',
})

const pdfUrl = ref<string>('')
const resumeSections = ref<ResumeSection[]>([])

const handleFileUpload = (file: File) => {
  console.log('上传文件:', file.name)
  
  // 检查是否是 PDF 文件
  if (file.type === 'application/pdf') {
    // 创建 Blob URL
    const blobUrl = URL.createObjectURL(file)
    pdfUrl.value = blobUrl
    console.log('PDF Blob URL:', blobUrl)
  } else {
    console.warn('请上传 PDF 文件')
  }
}

const handleAnalyze = (data: { input: string; file?: File; categories: any }) => {
  console.log('分析 JD:', data)
  // TODO: 实现 JD 分析逻辑
}

const handleSectionUpdate = (sections: ResumeSection[]) => {
  console.log('简历内容更新:', sections)
  // TODO: 实现简历内容更新逻辑
}

// 清理 Blob URL
onBeforeUnmount(() => {
  if (pdfUrl.value) {
    URL.revokeObjectURL(pdfUrl.value)
  }
})
</script>
