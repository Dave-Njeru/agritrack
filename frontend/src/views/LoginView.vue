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
          <div>
            <label for="email">
              <span>Work Email</span>
              <span>Field or Admin ID</span>
            </label>
            <div>
              <span>mail</span>
              <input
                autocomplete="email"
                type="email"
                placeholder="test@example.com"
                name="email"
                id="email"
                required
              />
            </div>
          </div>
          <!-- Password -->
          <div>
            <div>
              <label for="password">Password</label>
              <a href="#">Forgot password?</a>
            </div>
            <div>
              <span>lock</span>
              <input
                autocomplete="current-password"
                type="password"
                placeholder="********"
                name="password"
                id="password"
                required
              />
            </div>
          </div>
          <!-- Submit Button -->
          <button type="submit" id="submitBtn">
            <span>Sign In to AgriTrack</span>
            <span>arrow_forward</span>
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
</style>
