<template>
    <Layout>
        <template #title>
            <div class="teleport-title">
                <span style="font-family: genshin">椰羊 · 角色管理</span>
            </div>
        </template>
        <template #actions>
            <div class="actions">
                <div class="a-line">
                    <el-button type="primary" size="default" @click="openAddDialog">
                        <fa-icon icon="plus" /> 添加角色
                    </el-button>
                </div>
            </div>
        </template>
        <div :class="$style.container">
            <div v-if="characters.length === 0" :class="$style.empty">
                <el-empty description="暂无角色数据，请点击右上角添加" />
            </div>
            <div v-else :class="$style.cardList">
                <div
                    v-for="char in characters"
                    :key="char.name"
                    :class="$style.characterCard"
                >
                    <div :class="$style.avatarWrapper">
                        <img :src="char.avatar" :alt="char.name" :class="$style.avatar" />
                        <div :class="$style.rarity">{{ '★'.repeat(char.rarity) }}</div>
                    </div>
                    <div :class="$style.info">
                        <div :class="$style.name">{{ char.name }}</div>
                        <div :class="$style.tags">
                            <el-tag size="small" :class="$style.tag">{{ char.element }}</el-tag>
                            <el-tag size="small" :class="$style.tag">{{ char.weapon }}</el-tag>
                            <el-tag size="small" :class="$style.tag">{{ char.region }}</el-tag>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <el-dialog
            v-model="dialogVisible"
            title="添加角色"
            width="500px"
            :close-on-click-modal="false"
        >
            <el-form
                ref="formRef"
                :model="formData"
                :rules="formRules"
                label-width="80px"
                label-position="right"
            >
                <el-form-item label="姓名" prop="name">
                    <el-input v-model="formData.name" placeholder="请输入角色姓名" />
                </el-form-item>
                <el-form-item label="头像链接" prop="avatar">
                    <el-input v-model="formData.avatar" placeholder="请输入头像图片链接" />
                </el-form-item>
                <el-form-item label="稀有度" prop="rarity">
                    <el-rate v-model="formData.rarity" :max="5" />
                </el-form-item>
                <el-form-item label="元素" prop="element">
                    <el-input v-model="formData.element" placeholder="请输入元素类型" />
                </el-form-item>
                <el-form-item label="武器" prop="weapon">
                    <el-input v-model="formData.weapon" placeholder="请输入武器类型" />
                </el-form-item>
                <el-form-item label="地区" prop="region">
                    <el-input v-model="formData.region" placeholder="请输入所属地区" />
                </el-form-item>
            </el-form>
            <template #footer>
                <span class="dialog-footer">
                    <el-button @click="dialogVisible = false">取消</el-button>
                    <el-button type="primary" @click="handleSave">保存</el-button>
                </span>
            </template>
        </el-dialog>
    </Layout>
</template>

<script lang="ts">
import '@/styles/actions.scss'
import { ref, reactive, onMounted, defineComponent } from 'vue'
import { ElMessage, FormInstance, FormRules } from 'element-plus'
import { faPlus } from '@fortawesome/free-solid-svg-icons'
import { library } from '@fortawesome/fontawesome-svg-core'
import { Character } from './types'
import characterData from './data.json'
library.add(faPlus)

const STORAGE_KEY = 'cocogoat_roles_data'

export default defineComponent({
    name: 'RolesIndex',
    setup() {
        const characters = ref<Character[]>([])
        const dialogVisible = ref(false)
        const formRef = ref<FormInstance>()

        const formData = reactive<Character>({
            name: '',
            avatar: '',
            rarity: 5,
            element: '',
            weapon: '',
            region: '',
        })

        const formRules: FormRules = {
            name: [{ required: true, message: '请输入角色姓名', trigger: 'blur' }],
            avatar: [{ required: true, message: '请输入头像链接', trigger: 'blur' }],
            rarity: [{ required: true, message: '请选择稀有度', trigger: 'change' }],
            element: [{ required: true, message: '请输入元素类型', trigger: 'blur' }],
            weapon: [{ required: true, message: '请输入武器类型', trigger: 'blur' }],
            region: [{ required: true, message: '请输入所属地区', trigger: 'blur' }],
        }

        const saveToStorage = (data: Character[]) => {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(data))
            } catch (e) {
                console.error('Failed to save to localStorage:', e)
            }
        }

        const loadFromStorage = (): Character[] => {
            try {
                const data = localStorage.getItem(STORAGE_KEY)
                if (data) {
                    return JSON.parse(data) as Character[]
                }
            } catch (e) {
                console.error('Failed to load from localStorage:', e)
            }
            return []
        }

        const loadData = () => {
            const storedData = loadFromStorage()
            if (storedData.length > 0) {
                characters.value = storedData
            } else {
                characters.value = characterData as Character[]
            }
        }

        const openAddDialog = () => {
            dialogVisible.value = true
            formData.name = ''
            formData.avatar = ''
            formData.rarity = 5
            formData.element = ''
            formData.weapon = ''
            formData.region = ''
        }

        const handleSave = async () => {
            if (!formRef.value) return

            await formRef.value.validate((valid) => {
                if (valid) {
                    const exists = characters.value.some(
                        (char) => char.name === formData.name
                    )
                    if (exists) {
                        ElMessage.error('角色已存在，请勿重复添加')
                        return
                    }

                    const newCharacter: Character = { ...formData }
                    characters.value.push(newCharacter)

                    saveToStorage(characters.value)

                    ElMessage.success('角色添加成功')
                    dialogVisible.value = false
                }
            })
        }

        onMounted(() => {
            loadData()
        })

        return {
            characters,
            dialogVisible,
            formRef,
            formData,
            formRules,
            openAddDialog,
            handleSave,
        }
    },
})
</script>

<style lang="scss" module>
.container {
    padding: 20px;
}

.empty {
    padding: 60px 0;
}

.cardList {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
}

.characterCard {
    background: var(--c-white);
    border-radius: 8px;
    padding: 15px;
    box-shadow: var(--el-box-shadow-light);
    transition: all 0.3s;
    cursor: pointer;

    &:hover {
        transform: translateY(-5px);
        box-shadow: var(--el-box-shadow);
    }
}

.avatarWrapper {
    position: relative;
    text-align: center;
    margin-bottom: 10px;
}

.avatar {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid var(--el-color-primary-light-5);
}

.rarity {
    margin-top: 5px;
    color: #ff9900;
    font-size: 14px;
}

.info {
    text-align: center;
}

.name {
    font-size: 16px;
    font-weight: bold;
    color: var(--c-text);
    margin-bottom: 8px;
}

.tags {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 5px;
}

.tag {
    margin: 0;
}
</style>
