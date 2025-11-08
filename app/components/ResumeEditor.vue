<template>
  <div class="space-y-4">
    <UCard>
      <template #header>
        <h3 class="text-lg font-semibold">
          简历编辑区域
        </h3>
      </template>
      <!--
      <div  class="min-h-[400px] flex items-center justify-center border-2 border-dashed border-gray-300 rounded-lg bg-gray-50">
        <div class="text-center text-gray-500">
          <UIcon name="i-lucide-file-edit" class="w-16 h-16 mx-auto mb-4 text-gray-400" />
          <p class="text-lg">简历编辑器</p>
          <p class="text-sm mt-2">上传 PDF 后即可编辑</p>
        </div>
      </div> -->

      <div
        v-if="pdfUrl"
        class="grid grid-cols-2 gap-4 min-h-[800px]"
      >
        <!-- 左侧：PDF 预览 -->
        <div class="border rounded-lg overflow-hidden bg-gray-50">
          <div class="h-full overflow-auto p-4">
            <VuePdfEmbed
              annotation-layer
              text-layer
              :source="pdfUrl"
              class="w-full"
              @loaded="onPdfLoaded"
            >
              <template #after-page="{ page }">
                <div class="text-center py-2 text-sm text-gray-500">
                  第 {{ page }} 页 / 共 {{ totalPages }} 页
                </div>
              </template>
            </VuePdfEmbed>
          </div>
        </div>

        <!-- 右侧：文本编辑区域 -->
        <div class="space-y-4 overflow-auto">
          <div
            v-for="(section, index) in sections"
            :key="index"
            class="space-y-2"
          >
            <UFormGroup :label="section.title">
              <UTextarea
                v-model="section.content"
                :rows="section.rows || 4"
                size="md"
                @input="onSectionUpdate(index)"
              />
            </UFormGroup>
          </div>

          <UButton
            color="primary"
            icon="i-lucide-plus"
            @click="addSection"
          >
            添加新段落
          </UButton>
        </div>
      </div>
    </UCard>
  </div>
</template>

<script setup lang="ts">
import VuePdfEmbed from 'vue-pdf-embed'
import 'vue-pdf-embed/dist/styles/annotationLayer.css'
import 'vue-pdf-embed/dist/styles/textLayer.css'

interface ResumeSection {
  title: string
  content: string
  rows?: number
}

const pdfUrl = defineModel<string>('pdfUrl')
const sections = defineModel<ResumeSection[]>('sections', {
  default: () => [
    { title: '个人信息', content: '姓名：张三\n电话：138xxxx1234\n邮箱：zhangsan@example.com\n地址：北京市朝阳区', rows: 4 },
    { title: '教育背景', content: '2015-2019 北京大学 计算机科学与技术 本科\nGPA: 3.8/4.0', rows: 3 },
    { title: '工作经历', content: '2019.07 - 至今 某互联网公司 高级前端工程师\n- 负责公司核心产品的前端开发\n- 使用 Vue.js/React 构建高性能应用\n- 优化前端性能，提升用户体验', rows: 6 },
    { title: '项目经验', content: '项目名称：电商管理系统\n项目描述：负责前端架构设计和核心功能开发\n技术栈：Vue3 + TypeScript + Vite\n项目成果：上线后日活用户增长30%', rows: 6 },
    { title: '专业技能', content: '- 精通 JavaScript/TypeScript\n- 熟练掌握 Vue.js、React 框架\n- 熟悉前端工程化工具\n- 了解 Node.js 后端开发', rows: 5 },
    { title: '自我评价', content: '具有5年前端开发经验，熟悉现代前端技术栈，有良好的代码规范和团队协作能力。', rows: 3 }
  ]
})

const totalPages = ref(0)

const emit = defineEmits<{
  sectionUpdate: [sections: ResumeSection[]]
}>()

const onPdfLoaded = (pdf: any) => {
  totalPages.value = pdf.numPages
  console.log('PDF 加载完成，总页数:', totalPages.value)
}

const onSectionUpdate = (index: number) => {
  emit('sectionUpdate', sections.value)
}

const addSection = () => {
  sections.value.push({
    title: `新段落 ${sections.value.length + 1}`,
    content: '',
    rows: 4
  })
}
</script>
