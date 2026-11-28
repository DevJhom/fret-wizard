<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { useAuthStore } from '@stores/useAuthStore'
import { describeAuthError } from '@services/authErrors'
import AuthModal from '@components/AuthModal.vue'

const emit = defineEmits<{
  (e: 'open-library'): void
}>()

const authStore = useAuthStore()
const showAuth = ref(false)

const root = ref<HTMLElement | null>(null)
const avatarButton = ref<HTMLButtonElement | null>(null)
const nameInput = ref<HTMLInputElement | null>(null)
const isOpen = ref(false)
const isEditingName = ref(false)
const nameDraft = ref('')
const nameError = ref('')
const isSavingName = ref(false)
const isLoggingOut = ref(false)

const initial = computed(() => {
  const user = authStore.user
  const source = user?.username.trim() || user?.email || '?'
  return source.charAt(0).toUpperCase()
})

const open = () => {
  isOpen.value = true
}

const close = (returnFocus = false) => {
  isOpen.value = false
  isEditingName.value = false
  nameError.value = ''
  if (returnFocus) avatarButton.value?.focus()
}

const toggle = () => (isOpen.value ? close() : open())

const onPointerDown = (event: PointerEvent) => {
  if (root.value && !root.value.contains(event.target as Node)) close()
}

const onKeydown = (event: KeyboardEvent) => {
  if (event.key !== 'Escape') return
  if (isEditingName.value) {
    cancelNameEdit()
    return
  }
  close(true)
}

watch(isOpen, value => {
  if (value) {
    document.addEventListener('pointerdown', onPointerDown)
    document.addEventListener('keydown', onKeydown)
  } else {
    document.removeEventListener('pointerdown', onPointerDown)
    document.removeEventListener('keydown', onKeydown)
  }
})

onBeforeUnmount(() => {
  document.removeEventListener('pointerdown', onPointerDown)
  document.removeEventListener('keydown', onKeydown)
})

const startNameEdit = async () => {
  nameDraft.value = authStore.user?.username ?? ''
  nameError.value = ''
  isEditingName.value = true
  await nextTick()
  nameInput.value?.select()
}

const cancelNameEdit = () => {
  isEditingName.value = false
  nameError.value = ''
}

const saveName = async () => {
  const username = nameDraft.value.trim()
  if (!username) {
    nameError.value = 'Enter a display name'
    return
  }
  if (username === authStore.user?.username) {
    cancelNameEdit()
    return
  }
  isSavingName.value = true
  nameError.value = ''
  try {
    await authStore.updateUsername(username)
    isEditingName.value = false
  } catch (error) {
    const view = describeAuthError(error)
    nameError.value = view.fields.username || view.message
  } finally {
    isSavingName.value = false
  }
}

const openLibrary = () => {
  close()
  emit('open-library')
}

const logout = async () => {
  isLoggingOut.value = true
  try {
    await authStore.logout()
  } finally {
    isLoggingOut.value = false
    close()
  }
}
</script>

<template>
  <div ref="root" class="account-menu">
    <span v-if="authStore.importFailed" class="import-notice">
      We couldn't import the data saved in this browser.
      <button type="button" class="link-button" @click="authStore.importFailed = false">Dismiss</button>
    </span>
    <template v-if="authStore.isAuthenticated && authStore.user">
      <button
        ref="avatarButton"
        type="button"
        class="avatar avatar-button"
        :class="{ 'is-open': isOpen }"
        :aria-label="`Account: ${authStore.user.username}`"
        aria-haspopup="true"
        aria-controls="account-dropdown"
        :aria-expanded="isOpen"
        @click="toggle"
      >
        {{ initial }}
      </button>

      <div v-if="isOpen" id="account-dropdown" class="dropdown">
        <div class="profile">
          <span class="avatar avatar-large" aria-hidden="true">{{ initial }}</span>
          <div class="profile-text">
            <span class="profile-name">{{ authStore.user.username }}</span>
            <span class="profile-email">{{ authStore.user.email }}</span>
          </div>
        </div>

        <div class="section">
          <form v-if="isEditingName" class="name-form" @submit.prevent="saveName">
            <label class="name-label" for="display-name-input">Display name</label>
            <input
              id="display-name-input"
              ref="nameInput"
              v-model="nameDraft"
              class="name-input"
              maxlength="100"
              autocomplete="nickname"
              :aria-invalid="!!nameError"
              :aria-describedby="nameError ? 'display-name-error' : undefined"
              :disabled="isSavingName"
            >
            <span v-if="nameError" id="display-name-error" class="name-error">{{ nameError }}</span>
            <div class="name-actions">
              <button type="button" class="small-button" :disabled="isSavingName" @click="cancelNameEdit">Cancel</button>
              <button type="submit" class="small-button primary" :disabled="isSavingName">{{ isSavingName ? 'Saving…' : 'Save' }}</button>
            </div>
          </form>
          <button v-else type="button" class="item" @click="startNameEdit">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 20h4L19 9l-4-4L4 16z"/></svg>
            <span class="item-label">Change display name</span>
          </button>

          <button type="button" class="item" @click="openLibrary">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="7" height="16" rx="1.5"/><rect x="14" y="4" width="7" height="16" rx="1.5"/></svg>
            <span class="item-label">My Library</span>
          </button>
        </div>

        <div class="section">
          <button type="button" class="item" :disabled="isLoggingOut" @click="logout">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 4h3a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2h-3M10 17l5-5-5-5M15 12H4"/></svg>
            <span class="item-label">{{ isLoggingOut ? 'Logging out…' : 'Log out' }}</span>
          </button>
        </div>
      </div>
    </template>
    <button v-else-if="authStore.status === 'guest'" type="button" class="login-button" @click="showAuth = true">Login</button>
    <AuthModal v-if="showAuth" @close="showAuth = false"/>
  </div>
</template>

<style scoped lang="scss">
.account-menu {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.85rem;
}

.avatar {
  display: inline-flex;
  flex: none;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background-color: $yellow;
  color: $black;
  font-weight: 700;
  font-size: 1rem;
  line-height: 1;
  user-select: none;
}

.avatar-button {
  padding: 0;
  border: 2px solid transparent;
  cursor: pointer;
  transition: box-shadow 0.15s ease;

  &:hover,
  &.is-open {
    box-shadow: 0 0 0 3px var(--option-background-color);
  }

  &:focus-visible {
    outline: 2px solid $yellow;
    outline-offset: 3px;
  }
}

.avatar-large {
  width: 44px;
  height: 44px;
  font-size: 1.2rem;
}

.dropdown {
  position: absolute;
  top: calc(100% + 0.5rem);
  right: 0;
  z-index: 1030;
  width: min(290px, calc(100vw - 32px));
  padding: 0.375rem;
  border: 1px solid var(--card-border-color);
  border-radius: 12px;
  background-color: var(--card-background-color);
  box-shadow: 0 16px 40px -12px rgba(0, 0, 0, 0.45);
  text-align: start;
}

.profile {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0.625rem 0.75rem;
}

.profile-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.profile-name,
.profile-email {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.profile-name {
  font-size: 0.95rem;
  font-weight: 700;
}

.profile-email {
  color: var(--muted-text-color);
}

.section {
  display: flex;
  flex-direction: column;
  padding-top: 0.375rem;
  margin-top: 0.375rem;
  border-top: 1px solid var(--card-border-color);
}

.item {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  width: 100%;
  min-height: 40px;
  padding: 0 0.625rem;
  border: none;
  border-radius: 8px;
  background: none;
  color: inherit;
  font-size: 0.9rem;
  font-weight: 500;
  text-align: start;
  cursor: pointer;

  svg {
    flex: none;
    color: var(--muted-text-color);
  }

  &:hover:not(:disabled) {
    background-color: var(--option-background-color);

    svg {
      color: inherit;
    }
  }

  &:focus-visible {
    outline: 2px solid $yellow;
    outline-offset: -2px;
  }

  &:disabled {
    opacity: 0.6;
    cursor: default;
  }
}

.item-label {
  flex: 1;
}

.name-form {
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
  padding: 0.375rem 0.625rem 0.5rem;
}

.name-label {
  color: var(--muted-text-color);
  font-size: 0.8rem;
  font-weight: 600;
}

.name-input {
  height: 36px;
  padding: 0 0.625rem;
  border: 1px solid var(--accent-text-color);
  border-radius: 8px;
  background-color: var(--card-background-color);
  color: inherit;
  font-size: 0.9rem;
  outline: none;

  &[aria-invalid='true'] {
    border-color: $red;
  }
}

.name-error {
  color: $red;
  font-size: 0.8rem;
}

.name-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.375rem;
}

.small-button {
  padding: 0.3rem 0.75rem;
  border: none;
  border-radius: 8px;
  background-color: var(--option-background-color);
  color: inherit;
  font-weight: 600;

  &.primary {
    background-color: $yellow;
    color: $black;
  }

  &:disabled {
    opacity: 0.6;
  }

  &:focus-visible {
    outline: 2px solid $yellow;
    outline-offset: 2px;
  }
}

// Login is the call to action for guests, so it is yellow from the start
.login-button {
  padding: 0.35rem 0.8rem;
  border: none;
  border-radius: 8px;
  font-weight: 700;
  color: $black;
  background-color: $yellow;

  &:hover {
    filter: brightness(1.1);
  }
}

.import-notice {
  color: $gray-1;
}

.link-button {
  margin-left: 0.25rem;
  padding: 0;
  border: none;
  background: none;
  color: var(--accent-text-color);
  text-decoration: underline;
}
</style>
