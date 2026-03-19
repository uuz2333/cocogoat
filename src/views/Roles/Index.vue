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
                    <el-button type="primary" @click="dialogVisible = true">
                        <fa-icon icon="plus" /> 添加角色
                    </el-button>
                </div>
            </div>
        </template>
        <div :class="$style.container">
            <div v-if="roles.length === 0" :class="$style.empty">
                <el-empty description="暂无角色数据，请点击添加按钮录入角色" />
            </div>
            <div v-else :class="$style.grid">
                <div v-for="role in roles" :key="role.name" :class="$style.card">
                    <div :class="$style.avatar">
                        <img :src="role.avatar" :alt="role.name" @error="handleImageError" />
                    </div>
                    <div :class="$style.info">
                        <div :class="$style.name">{{ role.name }}</div>
                        <div :class="$style.meta">
                            <span :class="$style.rarity" :data-rarity="role.rarity">
                                {{ '★'.repeat(role.rarity) }}
                            </span>
                        </div>
                        <div :class="$style.details">
                            <span>{{ role.element }}</span>
                            <span>{{ role.weapon }}</span>
                            <span>{{ role.region }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <el-dialog v-model="dialogVisible" title="添加角色" width="500px" @close="resetForm">
            <el-form ref="formRef" :model="form" :rules="rules" label-width="80px">
                <el-form-item label="姓名" prop="name">
                    <el-input v-model="form.name" placeholder="请输入角色姓名" />
                </el-form-item>
                <el-form-item label="头像链接" prop="avatar">
                    <el-input v-model="form.avatar" placeholder="请输入头像图片链接" />
                </el-form-item>
                <el-form-item label="稀有度" prop="rarity">
                    <el-select v-model="form.rarity" placeholder="请选择稀有度">
                        <el-option :value="4" label="4星" />
                        <el-option :value="5" label="5星" />
                    </el-select>
                </el-form-item>
                <el-form-item label="元素" prop="element">
                    <el-select v-model="form.element" placeholder="请选择元素">
                        <el-option value="风" />
                        <el-option value="岩" />
                        <el-option value="雷" />
                        <el-option value="草" />
                        <el-option value="水" />
                        <el-option value="火" />
                        <el-option value="冰" />
                    </el-select>
                </el-form-item>
                <el-form-item label="武器" prop="weapon">
                    <el-select v-model="form.weapon" placeholder="请选择武器类型">
                        <el-option value="单手剑" />
                        <el-option value="双手剑" />
                        <el-option value="长柄武器" />
                        <el-option value="弓" />
                        <el-option value="法器" />
                    </el-select>
                </el-form-item>
                <el-form-item label="地区" prop="region">
                    <el-select v-model="form.region" placeholder="请选择地区">
                        <el-option value="蒙德" />
                        <el-option value="璃月" />
                        <el-option value="稻妻" />
                        <el-option value="须弥" />
                        <el-option value="枫丹" />
                        <el-option value="纳塔" />
                        <el-option value="至冬" />
                        <el-option value="其他" />
                    </el-select>
                </el-form-item>
            </el-form>
            <template #footer>
                <el-button @click="dialogVisible = false">取消</el-button>
                <el-button type="primary" @click="handleSave">保存</el-button>
            </template>
        </el-dialog>
    </Layout>
</template>

<script lang="ts">
import '@/styles/actions.scss'
import { ref, defineComponent, onMounted } from 'vue'
import { ElMessage, FormInstance, FormRules } from 'element-plus'
import { faPlus } from '@fortawesome/free-solid-svg-icons'
import { library } from '@fortawesome/fontawesome-svg-core'
import type { Role } from './typing'
import initialData from './data.json'

library.add(faPlus)

const STORAGE_KEY = 'cocogoat_roles_data'
const DATA_FILE_PATH = 'src/views/Roles/data.json'

export default defineComponent({
    name: 'RolesIndex',
    setup() {
        const roles = ref<Role[]>([])
        const dialogVisible = ref(false)
        const formRef = ref<FormInstance>()
        const fileHandle = ref<FileSystemFileHandle | null>(null)
        const form = ref<Role>({
            name: '',
            avatar: '',
            rarity: 5,
            element: '',
            weapon: '',
            region: '',
        })

        const rules: FormRules = {
            name: [{ required: true, message: '请输入角色姓名', trigger: 'blur' }],
            avatar: [{ required: true, message: '请输入头像链接', trigger: 'blur' }],
            rarity: [{ required: true, message: '请选择稀有度', trigger: 'change' }],
            element: [{ required: true, message: '请选择元素', trigger: 'change' }],
            weapon: [{ required: true, message: '请选择武器类型', trigger: 'change' }],
            region: [{ required: true, message: '请选择地区', trigger: 'change' }],
        }

        const loadRoles = () => {
            const stored = localStorage.getItem(STORAGE_KEY)
            if (stored) {
                roles.value = JSON.parse(stored)
            } else {
                roles.value = initialData as Role[]
            }
        }

        const saveToLocalStorage = () => {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(roles.value))
        }

        const saveToDataJson = async () => {
            const jsonData = JSON.stringify(roles.value, null, 4)
            if ('showSaveFilePicker' in window) {
                try {
                    if (!fileHandle.value) {
                        fileHandle.value = await (window as Window & { showSaveFilePicker: (options: unknown) => Promise<FileSystemFileHandle> }).showSaveFilePicker({
                            suggestedName: 'data.json',
                            types: [
                                {
                                    description: 'JSON 文件',
                                    accept: { 'application/json': ['.json'] },
                                },
                            ],
                        })
                    }
                    const writable = await fileHandle.value.createWritable()
                    await writable.write(jsonData)
                    await writable.close()
                    ElMessage.success('数据已保存到 data.json 文件')
                } catch (err) {
                    if ((err as Error).name !== 'AbortError') {
                        downloadJson(jsonData)
                    }
                }
            } else {
                downloadJson(jsonData)
            }
        }

        const downloadJson = (data: string) => {
            const blob = new Blob([data], { type: 'application/json' })
            const url = URL.createObjectURL(blob)
            const a = document.createElement('a')
            a.href = url
            a.download = 'data.json'
            document.body.appendChild(a)
            a.click()
            document.body.removeChild(a)
            URL.revokeObjectURL(url)
            ElMessage.success('data.json 文件已下载，请将其放到 src/views/Roles/ 目录下')
        }

        const resetForm = () => {
            form.value = {
                name: '',
                avatar: '',
                rarity: 5,
                element: '',
                weapon: '',
                region: '',
            }
            formRef.value?.resetFields()
        }

        const handleSave = async () => {
            if (!formRef.value) return
            await formRef.value.validate(async (valid) => {
                if (valid) {
                    const exists = roles.value.some((r) => r.name === form.value.name)
                    if (exists) {
                        ElMessage.error('角色已存在，请勿重复添加')
                        return
                    }
                    roles.value.push({ ...form.value })
                    saveToLocalStorage()
                    await saveToDataJson()
                    dialogVisible.value = false
                    resetForm()
                }
            })
        }

        const handleImageError = (e: Event) => {
            const target = e.target as HTMLImageElement
            target.src = 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"%3E%3Crect fill="%23ccc" width="100" height="100"/%3E%3Ctext x="50" y="50" text-anchor="middle" dy=".3em" fill="%23999"%3E暂无图片%3C/text%3E%3C/svg%3E'
        }

        onMounted(() => {
            loadRoles()
        })

        return {
            roles,
            dialogVisible,
            formRef,
            form,
            rules,
            handleSave,
            resetForm,
            handleImageError,
        }
    },
})
</script>

<style lang="scss" module>
.container {
    padding: 20px;
}

.empty {
    padding: 40px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
}

.card {
    background: var(--c-white);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: var(--el-box-shadow-base);
    transition: transform 0.3s, box-shadow 0.3s;

    &:hover {
        transform: translateY(-5px);
        box-shadow: var(--el-box-shadow-dark);
    }
}

.avatar {
    width: 100%;
    height: 180px;
    overflow: hidden;
    background: var(--c-background);

    img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
}

.info {
    padding: 12px;
}

.name {
    font-size: 16px;
    font-weight: 500;
    color: var(--c-text);
    margin-bottom: 4px;
}

.meta {
    margin-bottom: 4px;
}

.rarity {
    &[data-rarity='4'] {
        color: #a256e1;
    }
    &[data-rarity='5'] {
        color: #f1a030;
    }
}

.details {
    display: flex;
    gap: 8px;
    font-size: 12px;
    color: var(--c-text-sub);

    span {
        padding: 2px 6px;
        background: var(--c-background);
        border-radius: 4px;
    }
}
</style>
