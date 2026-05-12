<template>
  <div class="dashboard-page">
    <div class="welcome-section">
      <h2>Welcome to Vine Algorithm</h2>
      <p class="subtitle">Online Judge System</p>
    </div>
    
    <div class="stats-cards">
      <div class="stat-card">
        <div class="stat-icon questions">📝</div>
        <div class="stat-info">
          <div class="stat-value">100+</div>
          <div class="stat-label">Questions</div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon exams">📋</div>
        <div class="stat-info">
          <div class="stat-value">20+</div>
          <div class="stat-label">Exams</div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon users">👥</div>
        <div class="stat-info">
          <div class="stat-value">500+</div>
          <div class="stat-label">Users</div>
        </div>
      </div>
    </div>
    
    <div class="quick-actions">
      <button class="action-btn primary">
        <span class="btn-icon">📝</span>
        <span class="btn-text">Browse Questions</span>
      </button>
      <button class="action-btn secondary">
        <span class="btn-icon">📋</span>
        <span class="btn-text">View Exams</span>
      </button>
    </div>
  </div>
</template>

<script setup>
// Dashboard component
</script>

<style scoped>
.dashboard-page {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.welcome-section {
  text-align: center;
  padding: 3rem 0;
}

.welcome-section h2 {
  font-size: 2rem;
  font-weight: 700;
  color: #064e3b;
  margin-bottom: 0.5rem;
}

.subtitle {
  font-size: 1rem;
  color: #64748b;
}

.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: #fff;
  border-radius: 1rem;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.stat-icon {
  width: 48px;
  height: 48px;
  border-radius: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.stat-icon.questions {
  background: rgba(59, 130, 246, 0.1);
}

.stat-icon.exams {
  background: rgba(168, 85, 247, 0.1);
}

.stat-icon.users {
  background: rgba(34, 197, 94, 0.1);
}

.stat-info {
  display: flex;
  flex-direction: column;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.stat-label {
  font-size: 0.875rem;
  color: #64748b;
}

.quick-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.875rem 1.5rem;
  border-radius: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  border: none;
}

.action-btn.primary {
  background: linear-gradient(135deg, #22c55e, #059669);
  color: #fff;
  box-shadow: 0 4px 6px -1px rgba(34, 197, 94, 0.3);
}

.action-btn.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px -1px rgba(34, 197, 94, 0.4);
}

.action-btn.secondary {
  background: #fff;
  color: #064e3b;
  border: 1px solid #d1fae5;
}

.action-btn.secondary:hover {
  background: #f0fdf4;
}

.btn-icon {
  font-size: 1.25rem;
}
</style>