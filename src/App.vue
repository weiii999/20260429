<template>
  <div class="app-container">
    <!-- 頂部導航列 -->
    <div class="nav-bar">
      <button class="nav-btn" :class="{ active: currentTool === 'lottery' }" @click="currentTool = 'lottery'">1. ♻️ 隨機抽籤機</button>
      <button class="nav-btn" :class="{ active: currentTool === 'scoreboard' }" @click="currentTool = 'scoreboard'">2. 🌿 小組競賽記分板</button>
      <button class="nav-btn" :class="{ active: currentTool === 'timer' }" @click="currentTool = 'timer'">3. 🌍 小組報告計時器</button>
      <button class="nav-btn" :class="{ active: currentTool === 'exam' }" @click="currentTool = 'exam'">4. 📗 數位測驗系統</button>
    </div>

    <!-- 隨機抽籤機 -->
    <div v-show="currentTool === 'lottery'" class="toolkit-container">
      <h2 class="title">♻️ 資源回收：隨機抽籤機</h2>

      <div class="layout">
        <!-- 左側：設定區 -->
        <div class="settings-panel">
          <h3>📋 名單設定</h3>
          <textarea 
            v-model="rawInput" 
            placeholder="請輸入學生姓名或組別...&#10;（支援換行或逗號分隔）"
            rows="6"
          ></textarea>
          <button class="btn btn-primary" @click="importList">匯入 / 更新名單</button>
          
          <div class="options">
            <label class="checkbox-label">
              <input type="checkbox" v-model="excludeDrawn" />
              抽中後排除（避免重複中獎）
            </label>
          </div>

          <div class="status-box">
            目前候選：<strong>{{ candidates.length }}</strong> 人
          </div>
        </div>

        <!-- 右側：抽籤與結果區 -->
        <div class="draw-panel">
          <!-- 抽籤顯示螢幕 -->
          <div class="display-screen" :class="{ 'is-drawing': isDrawing, 'has-winner': !isDrawing && drawnList.length > 0 }">
            <span class="drawn-name">{{ displayName }}</span>
          </div>
          
          <!-- 操作按鈕 -->
          <div class="action-buttons">
            <button 
              v-if="!isDrawing" 
              class="btn btn-action btn-start" 
              @click="startDraw"
              :disabled="candidates.length === 0"
            >
              {{ candidates.length === 0 ? '請先匯入名單' : '▶ 開始抽籤' }}
            </button>
            <button 
              v-else 
              class="btn btn-action btn-stop" 
              @click="stopDraw"
            >
              ⏸ 停！
            </button>
          </div>

          <!-- 中獎名單 -->
          <div class="results" v-if="drawnList.length > 0">
            <div class="results-header">
              <h3>🏆 中獎名單</h3>
              <button class="btn-text" @click="clearResults">清空</button>
            </div>
            <div class="result-tags">
              <span v-for="(winner, index) in drawnList" :key="index" class="tag">
                {{ index + 1 }}. {{ winner }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 小組競賽記分板 -->
    <div v-show="currentTool === 'scoreboard'" class="scoreboard-container">
      <h2 class="title">🌿 綠色地球：小組競賽記分板</h2>

      <!-- 小組設定區 -->
      <div class="group-setup">
        <input 
          type="text" 
          v-model.trim="newGroupName" 
          placeholder="輸入新組別名稱..."
          @keyup.enter="addGroup"
        />
        <button class="btn btn-primary" @click="addGroup">新增組別</button>
      </div>

      <!-- 記分板列表 -->
      <div class="group-list">
        <div 
          v-for="(group, index) in sortedGroups" 
          :key="group.id" 
          class="group-item"
          :class="{ 'is-leader': index === 0 && group.score > 0 }"
        >
          <div class="rank">
            <span v-if="index === 0 && group.score > 0">👑</span>
            <span v-else>#{{ index + 1 }}</span>
          </div>
          <div class="name">{{ group.name }}</div>
          <div class="score">{{ group.score }} 分</div>
          <div class="controls">
            <button class="btn-score add" @click="changeScore(group, 5)">+5</button>
            <button class="btn-score add" @click="changeScore(group, 1)">+1</button>
            <button class="btn-score sub" @click="changeScore(group, -1)">-1</button>
            <button class="btn-remove" @click="removeGroup(group.id)">✕</button>
          </div>
        </div>
        <div v-if="groups.length === 0" class="no-groups">
          尚未新增任何組別
        </div>
      </div>
    </div>

    <!-- 小組報告計時器 -->
    <div v-show="currentTool === 'timer'" class="timer-container">
      <h2 class="title">🌍 節能減碳：小組報告計時器</h2>

      <div class="timer-card" :class="{ 'is-flashing': isFlashing, 'is-warning': timeLeft <= 10 && timeLeft > 0 && isRunning }">
        <div class="time-display">{{ formattedTime }}</div>
        
        <div class="timer-controls">
          <button class="btn btn-action btn-start" v-if="!isRunning" @click="startTimer" :disabled="timeLeft === 0">▶ 開始</button>
          <button class="btn btn-action btn-stop" v-else @click="pauseTimer">⏸ 暫停</button>
          <button class="btn btn-action btn-reset" @click="resetTimer">🔄 重設</button>
        </div>
        
        <div class="quick-set">
          <span>快速設定：</span>
          <button class="btn btn-primary" @click="setTimer(3)">3 分鐘</button>
          <button class="btn btn-primary" @click="setTimer(5)">5 分鐘</button>
          <button class="btn btn-primary" @click="setTimer(10)">10 分鐘</button>
        </div>
      </div>
    </div>

    <!-- 數位測驗系統 -->
    <div v-show="currentTool === 'exam'" class="exam-container">
      <h2 class="title">📗 環保小尖兵：數位測驗系統</h2>

      <!-- 區塊切換 (測驗卷 / 即時投票) -->
      <div class="exam-tabs">
        <button class="tab-btn" :class="{ active: examMode === 'quiz' }" @click="examMode = 'quiz'">互動測驗卷</button>
        <button class="tab-btn" :class="{ active: examMode === 'poll' }" @click="examMode = 'poll'">即時反饋 (投票)</button>
      </div>

      <!-- 測驗卷介面 -->
      <div v-if="examMode === 'quiz'" class="exam-card">
        <div v-if="examSubmitted" class="score-board">
          <h3>您的分數：<span :class="{'high-score': examScore >= 60, 'low-score': examScore < 60}">{{ examScore }}</span> 分</h3>
        </div>

        <div v-for="(q, index) in examQuestions" :key="q.id" class="question-block" :class="{'is-correct': examSubmitted && isCorrect(q), 'is-wrong': examSubmitted && !isCorrect(q)}">
          <h4>{{ index + 1 }}. {{ q.text }} <span class="q-type">({{ getQuestionTypeName(q.type) }})</span></h4>
          
          <div class="options-group">
            <label v-for="opt in q.options" :key="opt" class="option-label" :class="{'disabled-label': examSubmitted}">
              <!-- 根據題型切換 checkbox 或 radio -->
              <input v-if="q.type === 'multiple'" type="checkbox" :value="opt" v-model="q.userAnswer" :disabled="examSubmitted">
              <input v-else type="radio" :value="opt" v-model="q.userAnswer" :disabled="examSubmitted">
              {{ opt }}
            </label>
          </div>

          <!-- 提交後的解析與回饋 -->
          <div v-if="examSubmitted" class="feedback-box">
            <p v-if="isCorrect(q)" class="feedback-correct">✅ 答對了！</p>
            <p v-else class="feedback-wrong">❌ 答錯了。正確答案為：{{ Array.isArray(q.answer) ? q.answer.join(', ') : q.answer }}</p>
            <p class="explanation">💡 <strong>解析：</strong>{{ q.explanation }}</p>
          </div>
        </div>

        <div class="exam-actions">
          <button v-if="!examSubmitted" class="btn btn-primary btn-submit" @click="submitExam">交卷並計算分數</button>
          <button v-else class="btn btn-action btn-reset" @click="resetExam">重新測驗</button>
        </div>
      </div>

      <!-- 教師端即時投票介面 -->
      <div v-if="examMode === 'poll'" class="exam-card poll-card">
        <h3>🙋 教師發起即時問答</h3>
        
        <div v-if="!pollActive" class="poll-setup">
          <div class="form-group">
            <label>題目：</label>
            <input type="text" v-model="pollQuestion" placeholder="例如：大家覺得今天的課程難度如何？">
          </div>
          <div class="form-group">
            <label>選項：</label>
            <div v-for="(opt, idx) in pollOptions" :key="idx" class="poll-option-input">
              <input type="text" v-model="pollOptions[idx]" placeholder="輸入選項內容">
              <button class="btn-remove" @click="removePollOption(idx)" :title="pollOptions.length <= 2 ? '至少需保留兩個選項' : '移除選項'" :disabled="pollOptions.length <= 2">✕</button>
            </div>
            <button class="btn-text add-opt" @click="addPollOption">+ 新增選項</button>
          </div>
          <button class="btn btn-start poll-btn" @click="togglePoll">發起即時投票</button>
        </div>
        
        <div v-else class="poll-active">
          <div class="poll-header">
            <h4>{{ pollQuestion }}</h4>
            <span class="live-badge">🔴 Live 投票中...</span>
          </div>
          
          <div class="poll-results">
            <div v-for="(opt, idx) in pollOptions" :key="idx" class="result-bar-container">
              <div class="result-info">
                <span class="opt-name">{{ opt }}</span>
                <span class="opt-votes">{{ pollResults[idx] }} 票 ({{ getPollPercentage(idx) }}%)</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" :style="{ width: getPollPercentage(idx) + '%' }"></div>
              </div>
            </div>
            <div class="total-votes">總票數：{{ pollResults.reduce((a,b)=>a+b, 0) }}</div>
          </div>
          <button class="btn btn-stop poll-btn" @click="togglePoll">結束投票</button>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// =============================================
// 導航狀態管理
// =============================================
// 預設顯示隨機抽籤機 ('lottery' 或 'scoreboard')
const currentTool = ref('lottery');

// =============================================
// 隨機抽籤機
// =============================================

// 狀態管理 (抽籤機)
const rawInput = ref('');
const candidates = ref([]);
const excludeDrawn = ref(true); // 預設開啟「抽中後排除」
const drawnList = ref([]);

const isDrawing = ref(false);
const displayName = ref('等待抽籤...');
let drawInterval = null;

// 方法 (抽籤機)
const importList = () => {
  if (!rawInput.value.trim()) {
    alert('請輸入名單內容！');
    return;
  }
  
  // 利用正規表達式支援「換行」或「逗號」作為分隔符號
  const parsedList = rawInput.value
    .split(/[\n,，]+/)
    .map(item => item.trim())
    .filter(item => item !== '');
  
  // 使用 Set 移除輸入時的重複值
  candidates.value = [...new Set(parsedList)]; 
  displayName.value = '名單已更新，準備就緒！';
};

const startDraw = () => {
  if (candidates.value.length === 0) return;
  
  isDrawing.value = true;
  
  // 動態跳轉視覺效果：每 50 毫秒切換一次名字
  drawInterval = setInterval(() => {
    const randomIndex = Math.floor(Math.random() * candidates.value.length);
    displayName.value = candidates.value[randomIndex];
  }, 50); 
};

const stopDraw = () => {
  if (!isDrawing.value) return;
  
  clearInterval(drawInterval);
  isDrawing.value = false;
  
  // 決定最終中獎者 (確保最後停下來的是真正的隨機)
  const winnerIndex = Math.floor(Math.random() * candidates.value.length);
  const winner = candidates.value[winnerIndex];
  
  displayName.value = `🎉 ${winner} 🎉`;
  
  // 將中獎者加入名單
  drawnList.value.push(winner);
  
  // 如果勾選「抽中後排除」，則將該名單從候選陣列中移除
  if (excludeDrawn.value) {
    candidates.value.splice(winnerIndex, 1);
  }
};

const clearResults = () => {
  drawnList.value = [];
  displayName.value = '等待抽籤...';
};

// =============================================
// 小組競賽記分板
// =============================================

// 狀態管理 (記分板)
const groups = ref([]);
const newGroupName = ref('');
let nextGroupId = 1;

// Computed: 即時排序組別
const sortedGroups = computed(() => {
  // 先複製一份陣列再排序，避免直接修改原陣列
  return [...groups.value].sort((a, b) => b.score - a.score);
});

// 方法 (記分板)
const addGroup = () => {
  if (!newGroupName.value) {
    alert('請輸入組別名稱！');
    return;
  }
  groups.value.push({
    id: nextGroupId++,
    name: newGroupName.value,
    score: 0
  });
  newGroupName.value = ''; // 清空輸入框
};

const removeGroup = (groupId) => {
  groups.value = groups.value.filter(g => g.id !== groupId);
};

const changeScore = (group, amount) => {
  const targetGroup = groups.value.find(g => g.id === group.id);
  if (targetGroup) {
    targetGroup.score += amount;
  }
};

// =============================================
// 小組報告計時器
// =============================================

// 狀態管理 (計時器)
const timeLeft = ref(180); // 預設 3 分鐘 (180秒)
const isRunning = ref(false);
const isFlashing = ref(false);
let timerIntervalId = null;
let originalTime = 180;
let audioCtx = null;

// Computed: 格式化時間 MM:SS
const formattedTime = computed(() => {
  const m = Math.floor(timeLeft.value / 60).toString().padStart(2, '0');
  const s = (timeLeft.value % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
});

// 方法 (計時器)
const setTimer = (minutes) => {
  pauseTimer();
  timeLeft.value = minutes * 60;
  originalTime = timeLeft.value;
  isFlashing.value = false;
};

const playBeep = () => {
  try {
    if (!audioCtx) {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
    if (audioCtx.state === 'suspended') {
      audioCtx.resume();
    }
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.type = 'sine';
    osc.frequency.setValueAtTime(880, audioCtx.currentTime); // A5 頻率
    gain.gain.setValueAtTime(0.5, audioCtx.currentTime);
    osc.start();
    gain.gain.exponentialRampToValueAtTime(0.00001, audioCtx.currentTime + 0.5);
    osc.stop(audioCtx.currentTime + 0.5);
  } catch (e) {
    console.warn("瀏覽器不支援 Web Audio API 或尚未互動", e);
  }
};

const startTimer = () => {
  if (isRunning.value || timeLeft.value <= 0) return;
  
  // 初始化 AudioContext 解除部分瀏覽器的自動播放限制
  if (!audioCtx) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }

  isRunning.value = true;
  isFlashing.value = false;
  
  timerIntervalId = setInterval(() => {
    timeLeft.value--;
    
    if (timeLeft.value <= 0) {
      pauseTimer();
      isFlashing.value = true;
      // 連續發出三聲嗶聲提示
      playBeep();
      setTimeout(playBeep, 400);
      setTimeout(playBeep, 800);
    }
  }, 1000);
};

const pauseTimer = () => {
  isRunning.value = false;
  clearInterval(timerIntervalId);
};

const resetTimer = () => {
  pauseTimer();
  timeLeft.value = originalTime;
  isFlashing.value = false;
};

// =============================================
// 數位測驗系統
// =============================================

// 狀態管理 (測驗系統)
const examMode = ref('quiz'); // 'quiz' (測驗卷) 或 'poll' (即時投票)

// 測驗卷資料
const examQuestions = ref([
  {
    id: 1,
    type: 'tf',
    text: '🌱 廢電池可以直接丟入一般垃圾桶嗎？',
    options: ['是', '否'],
    answer: '否',
    userAnswer: '',
    explanation: '廢電池含有重金屬，必須投入專屬的廢電池回收筒，以免嚴重污染環境與水源。'
  },
  {
    id: 2,
    type: 'single',
    text: '♻️ 下列哪一項屬於正確的「資源回收物」？',
    options: ['擦過嘴的衛生紙', '沖洗乾淨的寶特瓶', '沾滿油污的紙餐盒', '破掉的陶瓷碗'],
    answer: '沖洗乾淨的寶特瓶',
    userAnswer: '',
    explanation: '衛生紙、沾滿油污無法清洗的紙餐盒與陶瓷皆屬於一般垃圾。乾淨的寶特瓶才是標準的回收物。'
  },
  {
    id: 3,
    type: 'multiple',
    text: '🍂 一般來說，廚餘可以分為哪幾類？（請複選）',
    options: ['養豬廚餘（熟廚餘）', '堆肥廚餘（生廚餘）', '塑膠廚餘', '金屬廚餘'],
    answer: ['養豬廚餘（熟廚餘）', '堆肥廚餘（生廚餘）'],
    userAnswer: [],
    explanation: '廚餘主要分為「養豬（熟）」與「堆肥（生）」兩類，塑膠與金屬絕對不可混入廚餘桶中。'
  }
]);
const examSubmitted = ref(false);
const examScore = ref(0);

// 投票系統資料
const pollQuestion = ref('');
const pollOptions = ref(['太簡單了', '難易適中', '太困難了']);
const pollActive = ref(false);
const pollResults = ref([0, 0, 0]);
let pollSimulateInterval = null;

// 方法 (測驗卷)
const getQuestionTypeName = (type) => {
  if (type === 'tf') return '是非題';
  if (type === 'single') return '單選題';
  return '複選題';
};

const isCorrect = (q) => {
  if (q.type === 'multiple') {
    // 陣列比較：長度相同且每個答案都有選到
    return q.answer.length === q.userAnswer.length && 
           q.answer.every(val => q.userAnswer.includes(val));
  }
  return q.answer === q.userAnswer;
};

const submitExam = () => {
  let score = 0;
  const scorePerQuestion = 100 / examQuestions.value.length;
  
  examQuestions.value.forEach(q => {
    if (isCorrect(q)) score += scorePerQuestion;
  });
  
  examScore.value = Math.round(score);
  examSubmitted.value = true;
};

const resetExam = () => {
  examQuestions.value.forEach(q => {
    q.userAnswer = q.type === 'multiple' ? [] : '';
  });
  examSubmitted.value = false;
  examScore.value = 0;
};

// 方法 (投票系統)
const addPollOption = () => pollOptions.value.push(`選項 ${pollOptions.value.length + 1}`);
const removePollOption = (idx) => pollOptions.value.splice(idx, 1);

const togglePoll = () => {
  if (pollActive.value) {
    // 停止投票
    pollActive.value = false;
    clearInterval(pollSimulateInterval);
  } else {
    // 發起投票
    if (!pollQuestion.value.trim()) return alert('請輸入投票題目！');
    pollActive.value = true;
    pollResults.value = pollOptions.value.map(() => 0); // 分數歸零
    
    // 模擬學生隨機投票的進件特效 (每 0.5 秒隨機加票)
    pollSimulateInterval = setInterval(() => {
      const randomIdx = Math.floor(Math.random() * pollOptions.value.length);
      pollResults.value[randomIdx]++;
    }, 500);
  }
};

const getPollPercentage = (idx) => {
  const total = pollResults.value.reduce((a, b) => a + b, 0);
  if (total === 0) return 0;
  return Math.round((pollResults.value[idx] / total) * 100);
};
</script>

<style scoped>
/*
  注意：以下 body 樣式應放置於全域 CSS 檔案中 (例如 src/style.css 或 main.js 引入的 CSS)，
  因為 scoped 樣式不會作用於元件外部的 body 元素。
*/
body {
  background: linear-gradient(135deg, #e8f5e9 0%, #aed581 100%); /* 清新環保綠漸變背景 */
  min-height: 100vh;
  margin: 0;
}

.app-container {
  padding: 20px;
}

.nav-bar {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 40px;
  background: #f9fbe7; /* 導航列背景改為淺米綠色 */
  padding: 15px 20px;
  border-radius: 15px; /* 更大的圓角 */
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.1); /* 更明顯的陰影 */
}

.nav-btn {
  padding: 12px 24px;
  font-size: 1.1rem;
  font-weight: bold;
  color: #607d8b; /* 深灰色文字 */
  background-color: #e8f5e9; /* 淺綠色背景 */
  border: none; /* 移除邊框 */
  border-radius: 25px; /* 膠囊形狀 */
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.08); /* 按鈕陰影 */
}

.nav-btn:hover {
  background-color: #c8e6c9; /* 懸停背景色 */
  transform: translateY(-2px); /* 輕微上浮效果 */
}

.nav-btn.active {
  color: #fff;
  background-color: #43a047; /* 環保綠色 */
  border-color: #2e7d32;
  box-shadow: 0 4px 8px rgba(67, 160, 71, 0.4); /* 激活按鈕的綠色陰影 */
}

.toolkit-container, .scoreboard-container, .exam-container {
  max-width: 800px;
  margin: 0 auto;
  font-family: 'Helvetica Neue', Arial, sans-serif;
  color: #2e3d32; /* 深苔綠色字體 */
  background: #f9fbe7; /* 工具區塊背景改為淺米綠色 */
  border-radius: 15px; /* 大圓角 */
  padding: 30px; /* 增加內邊距 */
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15); /* 更明顯的陰影 */
}

.title {
  text-align: center;
  color: #1b5e20; /* 深綠色標題 */
  margin: 0 0 40px 0; /* 調整標題間距 */
  font-size: 2.2rem; /* 增大標題字體 */
  font-weight: 700; /* 加粗 */
  letter-spacing: 1px; /* 增加字距 */
  text-shadow: 1px 1px 2px rgba(0,0,0,0.1); /* 輕微文字陰影 */
}

.layout {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center; /* 居中對齊 */
}

.settings-panel, .draw-panel {
  flex: 1;
  min-width: 300px;
  background: #f0f4c3; /* 淺草綠色背景 */
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08); /* 輕微陰影 */
  border: 1px solid #e0e0e0; /* 淺邊框 */
}

textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #a5d6a7; /* 淺綠色邊框 */
  border-radius: 8px;
  resize: vertical;
  margin-bottom: 15px;
  font-size: 16px;
  box-shadow: inset 0 1px 3px rgba(0,0,0,0.06); /* 內陰影 */
  background: #fcfdfa; /* 柔和輸入框背景 */
}

.options {
  margin: 15px 0;
}

.checkbox-label {
  cursor: pointer;
  font-weight: bold;
  color: #455a64; /* 深藍灰色 */
}

.status-box {
  margin-top: 15px;
  padding: 10px;
  background: #e8f5e9; /* 淺綠色背景 */
  border-radius: 6px;
  text-align: center;
  color: #2e7d32; /* 綠色文字 */
  font-weight: bold;
}

.display-screen {
  background: #e8f5e9; /* 淺綠色 */
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3px dashed #81c784; /* 淺綠色虛線 */
  border-radius: 12px;
  margin-bottom: 20px;
  transition: all 0.3s ease;
  box-shadow: inset 0 1px 5px rgba(0,0,0,0.1); /* 內陰影 */
}

.drawn-name {
  font-size: 2rem;
  font-weight: bold;
  color: #1b5e20; /* 更深的綠色 */
  text-align: center;
}

/* 抽籤時的動態效果 */
.is-drawing {
  border-color: #f39c12;
  background: #fffdf5;
  animation: shake 0.3s infinite; /* 加快震動 */
}
.is-drawing .drawn-name {
  color: #f39c12;
  transform: scale(1.1);
  transition: transform 0.1s;
}

/* 中獎後的強調效果 */
.has-winner {
  border-color: #27ae60;
  background: #f0fdf4;
  border-style: solid;
}
.has-winner .drawn-name {
  color: #27ae60;
  animation: pop 0.5s ease-out;
}

.action-buttons {
  text-align: center;
  margin-bottom: 20px;
}

.btn {
  padding: 10px 20px; /* 調整按鈕大小 */
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  font-weight: bold;
  transition: transform 0.2s, background 0.3s, box-shadow 0.3s; /* 增加陰影過渡 */
  box-shadow: 0 2px 4px rgba(0,0,0,0.1); /* 預設陰影 */
}

.btn:active {
  transform: scale(0.95);
  box-shadow: 0 1px 2px rgba(0,0,0,0.15) inset; /* 點擊時內陰影效果 */
}

.btn-primary {
  background: #4caf50; /* 主要按鈕改為綠色 */
  color: white;
  width: 100%;
  box-shadow: 0 4px 8px rgba(76, 175, 80, 0.3); /* 綠色按鈕陰影 */
}
.btn-primary:hover { background: #388e3c; }

.btn-action {
  font-size: 1.5rem;
  padding: 15px;
}

.btn-start { background: #2ecc71; color: white; }
.btn-start:hover { background: #27ae60; }
.btn-start:disabled { background: #95a5a6; cursor: not-allowed; }
.btn-start { box-shadow: 0 4px 8px rgba(46, 204, 113, 0.3); }

.btn-stop { background: #e74c3c; color: white; }
.btn-stop:hover { background: #c0392b; }
.btn-stop { box-shadow: 0 4px 8px rgba(231, 76, 60, 0.3); }

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.btn-text {
  background: none;
  border: none;
  color: #e74c3c;
  cursor: pointer;
  font-size: 0.9rem;
  text-decoration: underline;
}

.result-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.tag {
  background: #e8f5e9;
  border: 1px solid #2ecc71;
  color: #27ae60; /* 綠色文字 */
  padding: 6px 12px;
  border-radius: 20px;
  font-weight: bold;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

/* 動畫設定 */
@keyframes shake {
  0% { transform: translateX(0); }
  25% { transform: translateX(-2px); }
  50% { transform: translateX(0); }
  75% { transform: translateX(2px); }
  100% { transform: translateX(0); }
}

@keyframes pop {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}

.group-setup {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

.group-setup input {
  flex-grow: 1;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px; /* 圓角 */
  font-size: 16px;
  box-shadow: inset 0 1px 3px rgba(0,0,0,0.06);
  background: #fcfdfa;
}

.group-setup .btn-primary {
  flex-shrink: 0; /* 防止按鈕被壓縮 */
  width: auto; /* 覆蓋全域的 width: 100% */
  box-shadow: 0 4px 8px rgba(76, 175, 80, 0.3);
}

.group-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.group-item {
  display: grid;
  grid-template-columns: 50px 1fr 100px auto;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: #f0f4c3; /* 淺草綠色背景 */
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.08); /* 輕微陰影 */
  transition: all 0.3s ease;
  border-left: 5px solid transparent;
}

.group-item.is-leader {
  transform: translateY(-3px); /* 領先組別輕微上浮 */
  background: #fffbe6;
  border-left-color: #f59e0b; /* amber-500 */
  box-shadow: 0 4px 8px rgba(245, 158, 11, 0.2);
}

.rank {
  font-size: 1.2rem;
  font-weight: bold;
  color: #78909c; /* 淺藍灰色 */
  text-align: center;
}
.is-leader .rank {
  color: #f59e0b;
  font-size: 1.8rem;
}

.name {
  font-size: 1.2rem;
  font-weight: 600;
}

.score {
  font-size: 1.5rem;
  font-weight: bold;
  color: #43a047; /* 環保綠分數 */
  text-align: right;
}

.controls {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
}

.btn-score {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  color: white;
  font-size: 1.1rem; /* 增大字體 */
  font-weight: bold;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  cursor: pointer;
}
.btn-score.add { background-color: #2ecc71; }
.btn-score.sub { background-color: #e74c3c; }

.btn-remove {
  background: #bdc3c7;
  color: white;
  border: none;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  font-size: 0.9rem;
  cursor: pointer;
  margin-left: 10px;
}

.no-groups {
  text-align: center;
  color: #999;
  padding: 30px;
  background: #f0f4c3;
  border-radius: 10px;
}

/* ===================================== */
/* Timer Styles                          */
/* ===================================== */
.timer-container {
  max-width: 600px; /* 保持較窄 */
  margin: 0 auto;
}

.timer-card {
  background: #f9fbe7;
  border-radius: 12px;
  padding: 40px 20px;
  text-align: center;
  box-shadow: 0 8px 16px rgba(0,0,0,0.15); /* 更明顯的陰影 */
  transition: all 0.3s ease;
  border: 4px solid transparent;
}

.time-display {
  font-size: 7rem;
  font-weight: bold;
  color: #1b5e20; /* 深綠色計時 */
  font-family: 'Courier New', Courier, monospace;
  margin-bottom: 30px;
  line-height: 1;
}

.timer-controls {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 30px;
}

.timer-controls .btn-action {
  width: auto;
  min-width: 140px;
}

.btn-reset {
  background: #95a5a6;
  color: white;
  box-shadow: 0 4px 8px rgba(149, 165, 166, 0.3);
}
.btn-reset:hover { background: #7f8c8d; }

.quick-set {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  border-top: 2px dashed #ced4da;
  padding-top: 25px;
}

.quick-set span {
  font-weight: bold;
  color: #455a64;
}

.quick-set .btn {
  width: auto;
  padding: 8px 16px;
}

/* 倒數 10 秒警告跳動 */
.is-warning .time-display {
  color: #ff9800; /* 橘色 */
  animation: pulse 1s infinite;
}

/* 時間到閃爍效果 */
.is-flashing {
  border-color: #e74c3c;
  animation: flashBg 1s infinite;
  box-shadow: 0 0 20px rgba(231, 76, 60, 0.6); /* 閃爍時的紅色光暈 */
}
/* 已將重複的 .is-flashing 規則合併 */
.is-flashing .time-display {
  color: #e74c3c;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

@keyframes flashBg {
  0%, 100% { background: #f9fbe7; }
  50% { background: #fadbd8; }
}

/* ===================================== */
/* Exam System Styles                    */
/* ===================================== */
.exam-tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.tab-btn {
  padding: 10px 20px;
  border: 1px solid #ddd;
  background: #f0f4c3;
  border-radius: 25px; /* 膠囊形狀 */
  cursor: pointer;
  font-weight: bold;
  color: #607d8b;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.08);
}
.tab-btn:hover { background: #e6ee9c; }
.tab-btn.active {
  background: #2e7d32; /* 選擇狀態的深綠色 */
  color: #fff;
  border-color: #2e7d32;
}

.exam-card {
  background: #f9fbe7;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.08);
}

.score-board {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px;
  background: #f0f4c3;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}
.score-board h3 { margin: 0; }
.high-score { color: #27ae60; font-size: 2.5rem; } /* 增大分數 */
.low-score { color: #e74c3c; font-size: 2.5rem; } /* 增大分數 */

.question-block {
  margin-bottom: 30px;
  padding: 20px;
  border-radius: 8px;
  border: 1px solid #ecf0f1;
  transition: all 0.3s;
}
.question-block h4 {
  margin-top: 0;
  font-size: 1.2rem;
  line-height: 1.4;
}
.q-type {
  font-size: 0.9rem;
  color: #81c784; /* 淺綠色 */
  font-weight: normal;
}

.options-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 15px;
}
.option-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  padding: 10px; /* 增加點擊區域 */
  border-radius: 4px;
}
.option-label:hover:not(.disabled-label) { background: #e8f5e9; }
.disabled-label { cursor: not-allowed; opacity: 0.8; }

.is-correct { border-left: 5px solid #27ae60; background: #f0fdf4; }
.is-wrong { border-left: 5px solid #e74c3c; background: #fdf2f0; }
.feedback-box {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px dashed #bdc3c7;
}
.feedback-box p { margin-bottom: 8px; }
.feedback-correct { color: #27ae60; font-weight: bold; font-size: 1.1rem; }
.feedback-wrong { color: #e74c3c; font-weight: bold; font-size: 1.1rem; }
.explanation { color: #555; background: #e8f5e9; padding: 10px; border-radius: 6px; margin-top: 10px; }

.exam-actions { text-align: center; margin-top: 40px; }
.btn-submit { font-size: 1.2rem; padding: 15px 40px; width: auto; }

/* Poll Styles */
.poll-card { background: #f9fbe7; }
.poll-setup .form-group { margin-bottom: 20px; }
.poll-setup label { display: block; font-weight: bold; margin-bottom: 8px; }
.poll-setup input[type="text"] { /* 繼承 textarea 樣式 */
  width: 100%; padding: 10px; border: 1px solid #b0bec5; border-radius: 8px; font-size: 1rem; box-sizing: border-box;
  box-shadow: inset 0 1px 3px rgba(0,0,0,0.06);
  background: #fcfdfa;
}
.poll-option-input { display: flex; gap: 10px; margin-bottom: 10px; }
.add-opt { color: #4caf50; margin-top: 5px; padding: 5px 0; }
.add-opt:hover { color: #388e3c; }

.poll-header {
  display: flex;
  justify-content: space-between; /* 保持間距 */
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 2px solid #e0e0e0; /* 淺色分隔線 */
  padding-bottom: 15px;
}
.poll-header h4 { margin: 0; font-size: 1.3rem; }
.live-badge {
  background: #fee2e2; color: #dc2626; padding: 5px 10px; border-radius: 20px; font-weight: bold; font-size: 0.9rem; animation: pulse 1.5s infinite;
}

.poll-results { margin-bottom: 30px; }
.result-bar-container { margin-bottom: 15px; }
.result-info {
  display: flex; justify-content: space-between; margin-bottom: 5px; font-weight: bold; color: #37474f;
}
.progress-bar {
  height: 24px; background: #e0e0e0; border-radius: 12px; overflow: hidden;
}
.progress-fill {
  height: 100%; background: linear-gradient(90deg, #66bb6a, #43a047); transition: width 0.5s ease-out; /* 綠色進度條 */
}
.total-votes {
  text-align: right; color: #78909c; font-weight: bold; margin-top: 15px;
}
.poll-btn { font-size: 1.2rem; padding: 12px; }

/* Override some base inputs for better consistency */
input[type="radio"], input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}
</style>
