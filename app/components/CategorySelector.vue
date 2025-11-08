<template>
  <div class="flex gap-2">
    <USelect
      v-model="selectedIndustry"
      :items="industries"
      placeholder="行业类别"
      class="flex-1"
    />

    <USelect
      v-model="selectedProfession"
      :items="professions"
      placeholder="专业领域"
      class="flex-1"
    />

    <USelect
      v-model="selectedExperience"
      :items="experienceLevels"
      placeholder="工作年限"
      class="flex-1"
    />

    <USelect
      v-model="selectedLevel"
      :items="jobLevels"
      placeholder="职位级别"
      class="flex-1"
    />
  </div>
</template>

<script setup lang="ts">
const selectedIndustry = defineModel<string>('industry')
const selectedProfession = defineModel<string>('profession')
const selectedExperience = defineModel<string>('experience')
const selectedLevel = defineModel<string>('level')

const industries = [
  { label: '互联网/IT', value: '互联网/IT' },
  { label: '金融/银行', value: '金融/银行' },
  { label: '证券/投资', value: '证券/投资' },
  { label: '保险', value: '保险' },
  { label: '制造业', value: '制造业' },
  { label: '汽车/机械', value: '汽车/机械' },
  { label: '电子/半导体', value: '电子/半导体' },
  { label: '教育/培训', value: '教育/培训' },
  { label: '医疗/医药', value: '医疗/医药' },
  { label: '生物科技', value: '生物科技' },
  { label: '房地产/建筑', value: '房地产/建筑' },
  { label: '零售/电商', value: '零售/电商' },
  { label: '快消品', value: '快消品' },
  { label: '餐饮/酒店', value: '餐饮/酒店' },
  { label: '咨询服务', value: '咨询服务' },
  { label: '广告/营销', value: '广告/营销' },
  { label: '文化/娱乐', value: '文化/娱乐' },
  { label: '传媒/出版', value: '传媒/出版' },
  { label: '游戏/动漫', value: '游戏/动漫' },
  { label: '能源/化工', value: '能源/化工' },
  { label: '新能源', value: '新能源' },
  { label: '交通/物流', value: '交通/物流' },
  { label: '航空/航天', value: '航空/航天' },
  { label: '电信/通信', value: '电信/通信' },
  { label: '法律服务', value: '法律服务' },
  { label: '会计/审计', value: '会计/审计' },
  { label: '政府/公共事业', value: '政府/公共事业' },
  { label: '非盈利组织', value: '非盈利组织' },
  { label: '农业/林业', value: '农业/林业' },
  { label: '环保/绿色产业', value: '环保/绿色产业' },
]

const professions = [
  { label: '软件开发', value: '软件开发' },
  { label: '前端开发', value: '前端开发' },
  { label: '后端开发', value: '后端开发' },
  { label: '全栈开发', value: '全栈开发' },
  { label: '移动开发', value: '移动开发' },
  { label: '测试工程师', value: '测试工程师' },
  { label: '运维工程师', value: '运维工程师' },
  { label: '数据库管理', value: '数据库管理' },
  { label: '产品经理', value: '产品经理' },
  { label: '产品运营', value: '产品运营' },
  { label: '数据分析师', value: '数据分析师' },
  { label: '数据科学家', value: '数据科学家' },
  { label: '算法工程师', value: '算法工程师' },
  { label: '人工智能', value: '人工智能' },
  { label: '机器学习', value: '机器学习' },
  { label: '架构师', value: '架构师' },
  { label: '技术总监', value: '技术总监' },
  { label: '项目经理', value: '项目经理' },
  { label: '市场营销', value: '市场营销' },
  { label: '品牌策划', value: '品牌策划' },
  { label: '销售代表', value: '销售代表' },
  { label: '销售经理', value: '销售经理' },
  { label: '客户经理', value: '客户经理' },
  { label: '商务拓展', value: '商务拓展' },
  { label: '人力资源', value: '人力资源' },
  { label: '招聘专员', value: '招聘专员' },
  { label: '培训专员', value: '培训专员' },
  { label: '财务会计', value: '财务会计' },
  { label: '财务分析', value: '财务分析' },
  { label: '审计', value: '审计' },
  { label: '运营管理', value: '运营管理' },
  { label: '供应链管理', value: '供应链管理' },
  { label: '采购', value: '采购' },
  { label: 'UI设计师', value: 'UI设计师' },
  { label: 'UX设计师', value: 'UX设计师' },
  { label: '平面设计', value: '平面设计' },
  { label: '视觉设计', value: '视觉设计' },
  { label: '客户服务', value: '客户服务' },
  { label: '客服专员', value: '客服专员' },
  { label: '法务', value: '法务' },
  { label: '行政管理', value: '行政管理' },
  { label: '文案策划', value: '文案策划' },
  { label: '内容运营', value: '内容运营' },
  { label: '新媒体运营', value: '新媒体运营' },
]

const experienceLevels = [
  { label: '应届毕业生', value: '应届毕业生' },
  { label: '1-3年', value: '1-3年' },
  { label: '3-5年', value: '3-5年' },
  { label: '5-10年', value: '5-10年' },
  { label: '10年以上', value: '10年以上' },
]

const jobLevels = [
  { label: '实习生', value: '实习生' },
  { label: '初级', value: '初级' },
  { label: '中级', value: '中级' },
  { label: '高级', value: '高级' },
  { label: '专家', value: '专家' },
  { label: '经理', value: '经理' },
  { label: '高级经理', value: '高级经理' },
  { label: '总监', value: '总监' },
  { label: '副总裁', value: '副总裁' },
  { label: 'C级高管', value: 'C级高管' },
]
</script>

