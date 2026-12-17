<script setup>
import { ref, computed } from "vue";

// Handle password visibility toggle
const passwordVisible = ref(false);

function togglePasswordVisibility() {
  passwordVisible.value = !passwordVisible.value;
}

// Form data and validation
const form = ref({
  email: "",
  password: "",
});

const isFormValid = computed(() => {
  return form.value.email.trim() !== "" && form.value.password.trim() !== "";
});

// Loading state for form submission
const loading = ref(false);
</script>

<template>
  <!-- Body -->
  <main>
    <!-- Main -->
    <div class="content">
      <!-- Containter -->
      <div class="container">
        <!-- Logo Section-->
        <div class="login-logo">
          <div>
            <span class="material-symbols-outlined">eco</span>
          </div>
          <div>
            <span>AgriTrack</span>
            <span>v1.0</span>
          </div>
          <p>Crop Progress &amp; Field Management</p>
        </div>
        <!-- Role Selection -->
        <div class="role-select">
          <span class="material-symbols-outlined">verified_user</span>
          <p>
            Role is automatically derived from your verified account credentials
            (no manual role selector required).
          </p>
        </div>
        <!-- Login Form -->
        <form action="">
          <!-- Username -->
          <div class="username">
            <label for="email">
              <span>Work Email</span>
              <span>Field or Admin ID</span>
            </label>
            <div>
              <span class="material-symbols-outlined">mail</span>
              <input
                autocomplete="email"
                type="email"
                placeholder="test@example.com"
                id="email"
                required
                maxlength="254"
                autocapitalize="none"
                autocorrect="off"
                v-model.trim="form.email"
              />
            </div>
          </div>
          <!-- Password -->
          <div class="password">
            <div>
              <label for="password">Password</label>
              <a href="#">Forgot password?</a>
            </div>
            <div>
              <span class="material-symbols-outlined">lock</span>
              <input
                autocomplete="current-password"
                :type="passwordVisible ? 'text' : 'password'"
                placeholder="********"
                id="password"
                required
                maxlength="128"
                autocapitalize="none"
                autocorrect="off"
                v-model.trim="form.password"
              />
              <button type="button" @click="togglePasswordVisibility">
                <span class="material-symbols-outlined">
                  {{ passwordVisible ? "visibility_off" : "visibility" }}
                </span>
              </button>
            </div>
          </div>
          <!-- Submit Button -->
          <button type="submit" id="submitBtn" :disabled="!isFormValid">
            <template v-if="loading">
              <span class="material-symbols-outlined animate-spin">sync</span>
              <span>Authenticating credentials...</span>
            </template>

            <template v-else>
              <span>Sign In to AgriTrack</span>
              <span class="material-symbols-outlined">arrow_forward</span>
            </template>
          </button>
        </form>
      </div>
    </div>
  </main>
</template>

<style lang="scss" scoped>
main {
  background-color: var(--color-surface);
  font: var(--text-body-md);
  color: var(--color-on-surface);
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 200ms ease-in-out;
}

.content {
  width: 100%;
  max-width: 28rem;
}

.container {
  width: 100%;
  background-color: var(--color-surface-container-lowest);
  border-radius: var(--radius-xl);
  box-shadow:
    0 20px 25px -5px rgb(0 0 0 / 0.1),
    0 8px 10px -6px rgb(0 0 0 / 0.1);
  padding: var(--space-lg);
  display: flex;
  flex-direction: column;
  gap: var(--space-lg);
  overflow: hidden;

  @media (min-width: 768px) {
    padding: var(--space-xl);
  }
}

.login-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-xs);

  div:first-child {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 3rem;
    height: 3rem;
    border-radius: var(--radius-xl);
    color: var(--color-on-primary-container);
    background-color: var(--color-primary-container);
    box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
    margin-bottom: var(--space-xs);

    span {
      font-size: 1.75rem;
      font-variation-settings: "FILL" 1;
    }
  }

  div:nth-child(2) {
    display: flex;
    align-items: center;
    gap: 0.375rem;

    span:first-child {
      font: var(--text-headline-sm);
      color: var(--color-on-surface);
      letter-spacing: -0.025em;
    }

    span:last-child {
      padding: 0.125rem 0.375rem;
      background-color: var(--color-surface-container);
      border-radius: var(--radius-full);
      color: var(--color-secondary);
      font-size: 0.625rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }
  }

  p:last-child {
    font: var(--text-body-sm);
    color: var(--color-secondary);
  }
}

.role-select {
  display: flex;
  align-items: flex-start;
  gap: var(--space-sm);
  padding: var(--space-sm);
  border-radius: var(--radius-lg);
  background-color: var(--color-surface-container-low);
  color: var(--color-on-surface);

  span {
    color: var(--color-primary);
    font-size: 1.25rem;
    flex-shrink: 0;
    margin-top: 0.125rem;
    font-variation-settings: "FILL" 1;
  }

  p {
    font: var(--text-body-sm);
    color: var(--color-on-surface-variant);
    line-height: 1.375;
  }
}

form {
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

.username {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);

  label {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font: var(--text-label-md);
    color: var(--color-on-surface);

    span {
      &:last-child {
        font: var(--text-label-sm);
        font-weight: 400;
        color: var(--color-secondary);
      }
    }
  }

  div {
    position: relative;
    display: flex;
    align-items: center;

    span {
      position: absolute;
      left: 0.75rem;
      color: var(--color-secondary);
      font-size: 1.25rem;
      pointer-events: none;
    }

    input {
      width: 100%;
      height: 2.75rem;
      padding: 0 0.75rem 0 2.5rem;
      border: 0;
      border-radius: var(--radius-lg);
      background-color: var(--color-surface-container-lowest);
      color: var(--color-on-surface);
      font: var(--text-body-md);
      outline: 2px solid transparent;
      outline-offset: 2px;
      box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
      transition: box-shadow 150ms ease-in-out;

      &:focus {
        box-shadow: 0 0 0 2px var(--color-primary);
      }

      &::placeholder {
        color: var(--color-outline-variant);
        opacity: 1;
      }
    }
  }
}

.password {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);

  div:first-child {
    display: flex;
    justify-content: space-between;
    align-items: center;

    label {
      font: var(--text-label-md);
      color: var(--color-on-surface);
    }

    a {
      font: var(--text-label-sm);
      color: var(--color-primary);
      text-decoration: none;
      transition: color 150ms ease-in-out;

      &:hover {
        text-decoration: underline;
      }
    }
  }

  div:last-child {
    position: relative;
    display: flex;
    align-items: center;

    span {
      position: absolute;
      left: 0.75rem;
      color: var(--color-secondary);
      font-size: 1.25rem;
      pointer-events: none;
    }

    input {
      width: 100%;
      height: 2.75rem;
      padding: 0 2.5rem 0 2.5rem;
      border: 0;
      border-radius: var(--radius-lg);
      background-color: var(--color-surface-container-lowest);
      color: var(--color-on-surface);
      font: var(--text-body-md);
      outline: 2px solid transparent;
      outline-offset: 2px;
      box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
      transition: box-shadow 150ms ease-in-out;

      &:focus {
        box-shadow: 0 0 0 2px var(--color-primary);
      }

      &::placeholder {
        color: var(--color-outline-variant);
        opacity: 1;
      }
    }

    button {
      position: absolute;
      right: 0.25rem;
      height: 2.25rem;
      width: 2.25rem;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--color-secondary);
      border: 0;
      background: transparent;
      padding: 0;
      border-radius: var(--radius-default);
      cursor: pointer;
      transition: color 150ms ease-in-out;

      &:hover {
        color: var(--color-on-surface);
      }

      span {
        font-size: 1.25rem;
      }
    }
  }
}

button {
  width: 100%;
  height: 2.75rem;
  min-height: 2.75rem;
  margin-top: var(--space-xs);
  border: 0;
  padding: 0;
  cursor: pointer;
  border-radius: var(--radius-lg);
  background-color: var(--color-primary);
  color: var(--color-on-primary);
  font: var(--text-label-lg);
  box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  transition: all 150ms ease-in-out;

  &:hover {
    background-color: var(--color-primary-container);
  }

  &:disabled {
    cursor: not-allowed;
  }

  & .animate-spin {
    animation: spin 1s linear infinite;
  }
}

@keyframes spin {
  to {
    transform: rotate(-360deg);
  }
}
</style>
