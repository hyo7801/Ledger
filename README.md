<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>가계부</title>
<style>
  :root {
    --bg: #f4f6f8;
    --surface: #ffffff;
    --text: #191f28;
    --text-sub: #4e5968;
    --border: #e5e8eb;
    --primary: #3182f6;
    --primary-hover: #1b64da;
    --income: #059669;
    --income-bg: #ecfdf5;
    --expense: #dc2626;
    --expense-bg: #fef2f2;
    --radius: 14px;
    --shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    margin: 0;
    padding: 0;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    overflow-x: hidden;
    width: 100%;
  }

  body {
    padding-bottom: 104px;
  }

  .app {
    width: 100%;
    max-width: 520px;
    margin: 0 auto;
    padding: 16px 14px 24px;
  }

  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 14px;
  }

  .month-nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--surface);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 6px;
    width: 100%;
  }

  .month-title {
    font-size: 18px;
    font-weight: 700;
    text-align: center;
    white-space: nowrap;
  }

  button {
    font-family: inherit;
    font-size: 16px;
    font-weight: 600;
    min-height: 48px;
    border-radius: 12px;
    border: none;
    cursor: pointer;
    transition: background-color 0.15s ease, opacity 0.15s ease;
  }

  button:active {
    opacity: 0.85;
  }

  .btn-nav {
    background: #f2f4f6;
    color: var(--text);
    min-width: 56px;
    padding: 0 12px;
  }

  .card {
    background: var(--surface);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 16px;
    margin-bottom: 14px;
    width: 100%;
  }

  .alert-banner {
    background: #fffbeb;
    border: 1px solid #fde68a;
    color: #92400e;
    border-radius: 12px;
    padding: 12px 14px;
    font-size: 14px;
    line-height: 1.5;
    margin-bottom: 14px;
    display: none;
    word-break: keep-all;
  }

  .summary-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 10px;
  }

  .summary-box {
    border-radius: 12px;
    padding: 12px;
    background: #f9fafb;
    min-width: 0;
  }

  .summary-box.income { background: var(--income-bg); }
  .summary-box.expense { background: var(--expense-bg); }

  .summary-label {
    font-size: 13px;
    color: var(--text-sub);
    margin-bottom: 4px;
  }

  .summary-value {
    font-size: 17px;
    font-weight: 700;
    word-break: break-all;
  }

  .summary-box.income .summary-value { color: var(--income); }
  .summary-box.expense .summary-value { color: var(--expense); }

  .balance-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 14px;
    border-radius: 12px;
    background: #f2f4f6;
    gap: 8px;
  }

  .balance-label {
    font-size: 14px;
    color: var(--text-sub);
    white-space: nowrap;
  }

  .balance-value {
    font-size: 20px;
    font-weight: 800;
    word-break: break-all;
    text-align: right;
  }

  .section-title {
    font-size: 16px;
    font-weight: 700;
    margin: 0 0 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  .stat-item {
    margin-bottom: 12px;
  }

  .stat-item:last-child {
    margin-bottom: 0;
  }

  .stat-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    font-size: 14px;
    margin-bottom: 6px;
    gap: 8px;
  }

  .stat-cat {
    font-weight: 600;
    color: var(--text);
  }

  .stat-val {
    color: var(--text-sub);
    text-align: right;
    word-break: break-all;
  }

  .bar-track {
    width: 100%;
    height: 10px;
    border-radius: 999px;
    background: #e5e8eb;
    overflow: hidden;
  }

  .bar-fill {
    height: 100%;
    background: var(--primary);
    border-radius: 999px;
  }

  .tools-row {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 12px;
  }

  input, select, textarea {
    width: 100%;
    font-family: inherit;
    font-size: 16px;
    color: var(--text);
    background: #fff;
    border: 1px solid #d1d6db;
    border-radius: 12px;
    padding: 12px;
    min-height: 48px;
    outline: none;
  }

  input:focus, select:focus, textarea:focus {
    border-color: var(--primary);
    box-shadow: 0 0 0 3px rgba(49, 130, 246, 0.15);
  }

  .btn-secondary {
    background: #f2f4f6;
    color: var(--text);
    padding: 0 14px;
    width: 100%;
  }

  .btn-primary {
    background: var(--primary);
    color: #fff;
    padding: 0 16px;
  }

  .btn-primary:hover {
    background: var(--primary-hover);
  }

  .btn-danger {
    background: var(--expense-bg);
    color: var(--expense);
    padding: 0 14px;
  }

  .empty-state {
    text-align: center;
    color: var(--text-sub);
    font-size: 15px;
    padding: 28px 12px;
    line-height: 1.5;
  }

  .tx-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .tx-item {
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 12px;
    background: #fff;
  }

  .tx-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
    margin-bottom: 6px;
  }

  .tx-meta {
    min-width: 0;
  }

  .tx-date {
    font-size: 13px;
    color: var(--text-sub);
    margin-bottom: 2px;
  }

  .tx-category {
    display: inline-block;
    font-size: 13px;
    font-weight: 700;
    padding: 3px 8px;
    border-radius: 999px;
    margin-right: 4px;
  }

  .tx-category.income {
    background: var(--income-bg);
    color: var(--income);
  }

  .tx-category.expense {
    background: var(--expense-bg);
    color: var(--expense);
  }

  .tx-amount {
    font-size: 17px;
    font-weight: 800;
    white-space: nowrap;
    text-align: right;
  }

  .tx-amount.income { color: var(--income); }
  .tx-amount.expense { color: var(--expense); }

  .tx-memo {
    font-size: 15px;
    color: var(--text);
    margin: 6px 0 10px;
    word-break: break-word;
    white-space: pre-wrap;
  }

  .tx-actions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .bottom-bar {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(255, 255, 255, 0.96);
    border-top: 1px solid var(--border);
    padding: 10px 14px calc(10px + env(safe-area-inset-bottom));
    z-index: 20;
  }

  .bottom-bar-inner {
    max-width: 520px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(25, 31, 40, 0.45);
    display: none;
    align-items: flex-end;
    justify-content: center;
    z-index: 50;
    padding: 0;
  }

  .modal-backdrop.open {
    display: flex;
  }

  .modal {
    background: #fff;
    width: 100%;
    max-width: 520px;
    border-radius: 20px 20px 0 0;
    padding: 18px 16px calc(18px + env(safe-area-inset-bottom));
    max-height: 92vh;
    overflow-y: auto;
  }

  .modal-title {
    font-size: 18px;
    font-weight: 800;
    margin: 0 0 14px;
  }

  .form-group {
    margin-bottom: 12px;
  }

  .form-label {
    display: block;
    font-size: 14px;
    font-weight: 600;
    color: var(--text-sub);
    margin-bottom: 6px;
  }

  .type-toggle {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .btn-type {
    background: #f2f4f6;
    color: var(--text-sub);
  }

  .btn-type.active.expense {
    background: var(--expense);
    color: #fff;
  }

  .btn-type.active.income {
    background: var(--income);
    color: #fff;
  }

  .error-msg {
    color: var(--expense);
    font-size: 14px;
    font-weight: 600;
    margin-top: 6px;
    min-height: 20px;
  }

  .modal-actions {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-top: 14px;
  }

  .confirm-text {
    font-size: 16px;
    line-height: 1.5;
    margin: 0 0 16px;
    color: var(--text);
  }
</style>
</head>
<body>
  <div class="app">
    <div id="storageAlert" class="alert-banner" role="alert"></div>

    <div class="header">
      <div class="month-nav">
        <button id="prevMonthBtn" class="btn-nav" type="button" aria-label="이전 달">이전</button>
        <div id="monthTitle" class="month-title">0000년 0월</div>
        <button id="nextMonthBtn" class="btn-nav" type="button" aria-label="다음 달">다음</button>
      </div>
    </div>

    <section class="card" aria-label="월별 합계">
      <div class="summary-grid">
        <div class="summary-box income">
          <div class="summary-label">수입</div>
          <div id="totalIncome" class="summary-value">₩0</div>
        </div>
        <div class="summary-box expense">
          <div class="summary-label">지출</div>
          <div id="totalExpense" class="summary-value">₩0</div>
        </div>
      </div>
      <div class="balance-row">
        <div class="balance-label">이 달 잔액 (이월 없음)</div>
        <div id="totalBalance" class="balance-value">₩0</div>
      </div>
    </section>

    <section class="card" aria-label="지출 카테고리 통계">
      <h2 class="section-title">지출 카테고리 통계</h2>
      <div id="statsContainer"></div>
    </section>

    <section class="card" aria-label="기록 검색 및 목록">
      <h2 class="section-title">내역 목록</h2>
      <div class="tools-row">
        <input id="searchInput" type="search" placeholder="메모·카테고리 검색" autocomplete="off">
      </div>
      <div id="listContainer"></div>
    </section>
  </div>

  <div class="bottom-bar">
    <div class="bottom-bar-inner">
      <button id="exportCsvBtn" class="btn-secondary" type="button">전체 CSV 저장</button>
      <button id="openAddBtn" class="btn-primary" type="button">+ 기록 추가</button>
    </div>
  </div>

  <div id="entryModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <h2 id="modalTitle" class="modal-title">기록 추가</h2>
      <form id="entryForm" novalidate>
        <input id="entryId" type="hidden" value="">

        <div class="form-group">
          <span class="form-label">구분</span>
          <div class="type-toggle">
            <button id="typeExpenseBtn" class="btn-type active expense" type="button">지출</button>
            <button id="typeIncomeBtn" class="btn-type income" type="button">수입</button>
          </div>
        </div>

        <div class="form-group">
          <label class="form-label" for="entryDate">날짜 (한국 시간 기준)</label>
          <input id="entryDate" type="date" required>
        </div>

        <div class="form-group">
          <label class="form-label" for="entryAmount">금액 (1원 이상 정수)</label>
          <input id="entryAmount" type="text" inputmode="numeric" placeholder="예: 12000" autocomplete="off">
        </div>

        <div class="form-group">
          <label class="form-label" for="entryCategory">카테고리</label>
          <select id="entryCategory"></select>
        </div>

        <div class="form-group">
          <label class="form-label" for="entryMemo">메모</label>
          <input id="entryMemo" type="text" placeholder="메모를 입력하세요" autocomplete="off">
        </div>

        <div id="formError" class="error-msg" role="alert"></div>

        <div class="modal-actions">
          <button id="cancelEntryBtn" class="btn-secondary" type="button">취소</button>
          <button id="saveEntryBtn" class="btn-primary" type="submit">저장</button>
        </div>
      </form>
    </div>
  </div>

  <div id="confirmModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="confirmTitle">
    <div class="modal">
      <h2 id="confirmTitle" class="modal-title">삭제 확인</h2>
      <p id="confirmText" class="confirm-text">이 기록을 삭제하시겠습니까?</p>
      <div class="modal-actions">
        <button id="cancelDeleteBtn" class="btn-secondary" type="button">취소</button>
        <button id="confirmDeleteBtn" class="btn-danger" type="button">삭제</button>
      </div>
    </div>
  </div>

<script>
(function () {
  "use strict";

  const STORAGE_KEY = "ledger_app_records_v1";
  const CATEGORIES = {
    expense: ["식비", "교통", "주거", "통신", "쇼핑", "의료", "문화", "기타"],
    income: ["급여", "용돈", "기타"]
  };

  let records = [];
  let storageHealthy = true;
  let currentType = "expense";
  let pendingDeleteId = null;

  const kstToday = getKstDateParts();
  let viewYear = kstToday.year;
  let viewMonth = kstToday.month; // 1 ~ 12

  const el = {
    storageAlert: document.getElementById("storageAlert"),
    prevMonthBtn: document.getElementById("prevMonthBtn"),
    nextMonthBtn: document.getElementById("nextMonthBtn"),
    monthTitle: document.getElementById("monthTitle"),
    totalIncome: document.getElementById("totalIncome"),
    totalExpense: document.getElementById("totalExpense"),
    totalBalance: document.getElementById("totalBalance"),
    statsContainer: document.getElementById("statsContainer"),
    searchInput: document.getElementById("searchInput"),
    listContainer: document.getElementById("listContainer"),
    exportCsvBtn: document.getElementById("exportCsvBtn"),
    openAddBtn: document.getElementById("openAddBtn"),
    entryModal: document.getElementById("entryModal"),
    modalTitle: document.getElementById("modalTitle"),
    entryForm: document.getElementById("entryForm"),
    entryId: document.getElementById("entryId"),
    typeExpenseBtn: document.getElementById("typeExpenseBtn"),
    typeIncomeBtn: document.getElementById("typeIncomeBtn"),
    entryDate: document.getElementById("entryDate"),
    entryAmount: document.getElementById("entryAmount"),
    entryCategory: document.getElementById("entryCategory"),
    entryMemo: document.getElementById("entryMemo"),
    formError: document.getElementById("formError"),
    cancelEntryBtn: document.getElementById("cancelEntryBtn"),
    confirmModal: document.getElementById("confirmModal"),
    confirmText: document.getElementById("confirmText"),
    cancelDeleteBtn: document.getElementById("cancelDeleteBtn"),
    confirmDeleteBtn: document.getElementById("confirmDeleteBtn")
  };

  function getKstDateParts() {
    const formatter = new Intl.DateTimeFormat("en-CA", {
      timeZone: "Asia/Seoul",
      year: "numeric",
      month: "2-digit",
      day: "2-digit"
    });
    const parts = formatter.formatToParts(new Date());
    const map = {};
    for (let i = 0; i < parts.length; i += 1) {
      map[parts[i].type] = parts[i].value;
    }
    return {
      year: Number(map.year),
      month: Number(map.month),
      day: Number(map.day),
      ymd: map.year + "-" + map.month + "-" + map.day
    };
  }

  function formatWon(amount) {
    const num = Math.trunc(Number(amount) || 0);
    if (num < 0) {
      return "-₩" + Math.abs(num).toLocaleString("ko-KR");
    }
    return "₩" + num.toLocaleString("ko-KR");
  }

  function showStorageAlert(message) {
    if (!message) {
      el.storageAlert.style.display = "none";
      el.storageAlert.textContent = "";
      return;
    }
    el.storageAlert.textContent = message;
    el.storageAlert.style.display = "block";
  }

  function isValidRecord(item) {
    if (!item || typeof item !== "object") return false;
    if (typeof item.id !== "string" || !item.id) return false;
    if (item.type !== "income" && item.type !== "expense") return false;
    if (typeof item.date !== "string" || !/^\d{4}-\d{2}-\d{2}$/.test(item.date)) return false;
    if (typeof item.amount !== "number" || !Number.isInteger(item.amount) || item.amount < 1) return false;
    if (typeof item.category !== "string" || !item.category) return false;
    if (typeof item.memo !== "string") return false;
    return true;
  }

  function loadRecords() {
    try {
      const raw = window.localStorage.getItem(STORAGE_KEY);
      if (raw === null) {
        records = [];
        storageHealthy = true;
        return;
      }
      const parsed = JSON.parse(raw);
      if (!Array.isArray(parsed)) {
        storageHealthy = false;
        records = [];
        showStorageAlert("저장된 데이터가 손상되어 기존 데이터를 보호하기 위해 불러오기 및 덮어쓰기를 중단했습니다.");
        return;
      }
      const valid = [];
      for (let i = 0; i < parsed.length; i += 1) {
        if (isValidRecord(parsed[i])) {
          valid.push(parsed[i]);
        } else {
          storageHealthy = false;
        }
      }
      records = valid;
      if (!storageHealthy) {
        showStorageAlert("일부 저장 데이터가 손상되어 기존 데이터를 덮어쓰지 않고 읽기 전용 상태로 열었습니다.");
      }
    } catch (err) {
      storageHealthy = false;
      records = [];
      showStorageAlert("브라우저 저장소(localStorage)를 읽을 수 없습니다. 기존 데이터를 보호하기 위해 저장 기능이 제한됩니다.");
    }
  }

  function saveRecords() {
    if (!storageHealthy) {
      showStorageAlert("기존 데이터 보호를 위해 저장을 중단했습니다. 손상된 저장 데이터를 확인해 주세요.");
      return false;
    }
    try {
      window.localStorage.setItem(STORAGE_KEY, JSON.stringify(records));
      showStorageAlert("");
      return true;
    } catch (err) {
      showStorageAlert("저장에 실패했습니다. 저장 공간이 부족하거나 브라우저 설정으로 저장이 차단되었습니다.");
      return false;
    }
  }

  function getMonthKey(year, month) {
    return String(year) + "-" + String(month).padStart(2, "0");
  }

  function sortByDateDesc(list) {
    return list.slice().sort(function (a, b) {
      if (a.date !== b.date) return b.date.localeCompare(a.date);
      return (b.updatedAt || 0) - (a.updatedAt || 0);
    });
  }

  function getMonthRecords() {
    const key = getMonthKey(viewYear, viewMonth);
    const filtered = records.filter(function (item) {
      return item.date.slice(0, 7) === key;
    });
    return sortByDateDesc(filtered);
  }

  function renderCategoryOptions(selectedCategory) {
    const list = CATEGORIES[currentType];
    el.entryCategory.textContent = "";
    for (let i = 0; i < list.length; i += 1) {
      const opt = document.createElement("option");
      opt.value = list[i];
      opt.textContent = list[i];
      if (selectedCategory && selectedCategory === list[i]) {
        opt.selected = true;
      }
      el.entryCategory.appendChild(opt);
    }
  }

  function setEntryType(type, selectedCategory) {
    currentType = type === "income" ? "income" : "expense";
    el.typeExpenseBtn.classList.toggle("active", currentType === "expense");
    el.typeIncomeBtn.classList.toggle("active", currentType === "income");
    renderCategoryOptions(selectedCategory);
  }

  function render() {
    el.monthTitle.textContent = viewYear + "년 " + viewMonth + "월";

    const monthItems = getMonthRecords();
    let incomeSum = 0;
    let expenseSum = 0;
    const expenseByCat = {};

    for (let i = 0; i < monthItems.length; i += 1) {
      const item = monthItems[i];
      if (item.type === "income") {
        incomeSum += item.amount;
      } else {
        expenseSum += item.amount;
        expenseByCat[item.category] = (expenseByCat[item.category] || 0) + item.amount;
      }
    }

    el.totalIncome.textContent = formatWon(incomeSum);
    el.totalExpense.textContent = formatWon(expenseSum);
    el.totalBalance.textContent = formatWon(incomeSum - expenseSum);

    renderStats(expenseByCat, expenseSum);
    renderList(monthItems);
  }

  function renderStats(expenseByCat, expenseSum) {
    el.statsContainer.textContent = "";
    const entries = Object.keys(expenseByCat)
      .map(function (cat) {
        return { category: cat, amount: expenseByCat[cat] };
      })
      .sort(function (a, b) {
        return b.amount - a.amount;
      });

    if (entries.length === 0 || expenseSum === 0) {
      const empty = document.createElement("div");
      empty.className = "empty-state";
      empty.textContent = "이번 달 지출 내역이 없어 통계를 표시할 수 없습니다.";
      el.statsContainer.appendChild(empty);
      return;
    }

    for (let i = 0; i < entries.length; i += 1) {
      const row = entries[i];
      const pct = (row.amount / expenseSum) * 100;
      const itemEl = document.createElement("div");
      itemEl.className = "stat-item";

      const head = document.createElement("div");
      head.className = "stat-head";

      const catSpan = document.createElement("span");
      catSpan.className = "stat-cat";
      catSpan.textContent = row.category;

      const valSpan = document.createElement("span");
      valSpan.className = "stat-val";
      valSpan.textContent = formatWon(row.amount) + " (" + pct.toFixed(1) + "%)";

      head.appendChild(catSpan);
      head.appendChild(valSpan);

      const track = document.createElement("div");
      track.className = "bar-track";

      const fill = document.createElement("div");
      fill.className = "bar-fill";
      fill.style.width = Math.min(100, Math.max(0, pct)) + "%";

      track.appendChild(fill);
      itemEl.appendChild(head);
      itemEl.appendChild(track);
      el.statsContainer.appendChild(itemEl);
    }
  }

  function renderList(monthItems) {
    el.listContainer.textContent = "";
    const query = el.searchInput.value.trim().toLowerCase();

    const filtered = monthItems.filter(function (item) {
      if (!query) return true;
      return (
        item.category.toLowerCase().indexOf(query) !== -1 ||
        item.memo.toLowerCase().indexOf(query) !== -1
      );
    });

    if (monthItems.length === 0) {
      const empty = document.createElement("div");
      empty.className = "empty-state";
      empty.textContent = "이 달에 저장된 기록이 없습니다. 아래의 '+ 기록 추가' 버튼으로 첫 내역을 입력해 보세요.";
      el.listContainer.appendChild(empty);
      return;
    }

    if (filtered.length === 0) {
      const empty = document.createElement("div");
      empty.className = "empty-state";
      empty.textContent = "검색어와 일치하는 기록이 없습니다.";
      el.listContainer.appendChild(empty);
      return;
    }

    const listEl = document.createElement("div");
    listEl.className = "tx-list";

    for (let i = 0; i < filtered.length; i += 1) {
      const item = filtered[i];

      const card = document.createElement("div");
      card.className = "tx-item";

      const top = document.createElement("div");
      top.className = "tx-top";

      const meta = document.createElement("div");
      meta.className = "tx-meta";

      const dateEl = document.createElement("div");
      dateEl.className = "tx-date";
      dateEl.textContent = item.date;

      const catBadge = document.createElement("span");
      catBadge.className = "tx-category " + item.type;
      catBadge.textContent = (item.type === "income" ? "수입 · " : "지출 · ") + item.category;

      meta.appendChild(dateEl);
      meta.appendChild(catBadge);

      const amountEl = document.createElement("div");
      amountEl.className = "tx-amount " + item.type;
      amountEl.textContent = (item.type === "income" ? "+" : "-") + formatWon(item.amount);

      top.appendChild(meta);
      top.appendChild(amountEl);

      const memoEl = document.createElement("div");
      memoEl.className = "tx-memo";
      memoEl.textContent = item.memo || "(메모 없음)";

      const actions = document.createElement("div");
      actions.className = "tx-actions";

      const editBtn = document.createElement("button");
      editBtn.type = "button";
      editBtn.className = "btn-secondary";
      editBtn.textContent = "수정";
      editBtn.addEventListener("click", function () {
        openEditModal(item);
      });

      const delBtn = document.createElement("button");
      delBtn.type = "button";
      delBtn.className = "btn-danger";
      delBtn.textContent = "삭제";
      delBtn.addEventListener("click", function () {
        openDeleteModal(item);
      });

      actions.appendChild(editBtn);
      actions.appendChild(delBtn);

      card.appendChild(top);
      card.appendChild(memoEl);
      card.appendChild(actions);
      listEl.appendChild(card);
    }

    el.listContainer.appendChild(listEl);
  }

  function openAddModal() {
    el.modalTitle.textContent = "기록 추가";
    el.entryId.value = "";
    el.entryDate.value = getKstDateParts().ymd;
    el.entryAmount.value = "";
    el.entryMemo.value = "";
    el.formError.textContent = "";
    setEntryType("expense");
    el.entryModal.classList.add("open");
  }

  function openEditModal(item) {
    el.modalTitle.textContent = "기록 수정";
    el.entryId.value = item.id;
    el.entryDate.value = item.date;
    el.entryAmount.value = String(item.amount);
    el.entryMemo.value = item.memo;
    el.formError.textContent = "";
    setEntryType(item.type, item.category);
    el.entryModal.classList.add("open");
  }

  function closeEntryModal() {
    el.entryModal.classList.remove("open");
  }

  function openDeleteModal(item) {
    pendingDeleteId = item.id;
    el.confirmText.textContent = item.date + " " + item.category + " " + formatWon(item.amount) + " 기록을 삭제하시겠습니까?";
    el.confirmModal.classList.add("open");
  }

  function closeDeleteModal() {
    pendingDeleteId = null;
    el.confirmModal.classList.remove("open");
  }

  function parseValidAmount(raw) {
    const cleaned = String(raw).replace(/,/g, "").trim();
    if (!cleaned) {
      return { ok: false, message: "금액을 입력해 주세요." };
    }
    if (!/^-?\d+(\.\d+)?$/.test(cleaned)) {
      return { ok: false, message: "금액은 숫자만 입력해 주세요." };
    }
    if (cleaned.indexOf(".") !== -1) {
      return { ok: false, message: "소수는 입력할 수 없습니다. 1원 이상의 정수만 입력해 주세요." };
    }
    const num = Number(cleaned);
    if (!Number.isSafeInteger(num) || num < 1) {
      return { ok: false, message: "금액은 1원 이상의 정수만 입력할 수 있습니다." };
    }
    return { ok: true, value: num };
  }

  function handleSave(event) {
    event.preventDefault();
    el.formError.textContent = "";

    const dateVal = el.entryDate.value.trim();
    if (!/^\d{4}-\d{2}-\d{2}$/.test(dateVal)) {
      el.formError.textContent = "날짜를 올바르게 선택해 주세요.";
      return;
    }

    const amountCheck = parseValidAmount(el.entryAmount.value);
    if (!amountCheck.ok) {
      el.formError.textContent = amountCheck.message;
      return;
    }

    const categoryVal = el.entryCategory.value;
    if (!categoryVal) {
      el.formError.textContent = "카테고리를 선택해 주세요.";
      return;
    }

    const memoVal = el.entryMemo.value;
    const idVal = el.entryId.value;
    const prevRecords = records.slice();

    if (idVal) {
      const idx = records.findIndex(function (r) { return r.id === idVal; });
      if (idx === -1) {
        el.formError.textContent = "수정할 기록을 찾을 수 없습니다.";
        return;
      }
      records[idx] = {
        id: idVal,
        type: currentType,
        date: dateVal,
        amount: amountCheck.value,
        category: categoryVal,
        memo: memoVal,
        updatedAt: Date.now()
      };
    } else {
      records.push({
        id: "tx_" + Date.now() + "_" + Math.random().toString(36).slice(2, 8),
        type: currentType,
        date: dateVal,
        amount: amountCheck.value,
        category: categoryVal,
        memo: memoVal,
        updatedAt: Date.now()
      });
    }

    if (!saveRecords()) {
      records = prevRecords;
      el.formError.textContent = "저장에 실패하여 변경사항이 적용되지 않았습니다.";
      return;
    }

    const parts = dateVal.split("-");
    viewYear = Number(parts[0]);
    viewMonth = Number(parts[1]);

    closeEntryModal();
    render();
  }

  function handleConfirmDelete() {
    if (!pendingDeleteId) return;
    const prevRecords = records.slice();
    records = records.filter(function (r) { return r.id !== pendingDeleteId; });
    if (!saveRecords()) {
      records = prevRecords;
    }
    closeDeleteModal();
    render();
  }

  function escapeCsvField(val) {
    const str = String(val === undefined || val === null ? "" : val);
    if (str.indexOf('"') !== -1 || str.indexOf(",") !== -1 || str.indexOf("\n") !== -1) {
      return '"' + str.replace(/"/g, '""') + '"';
    }
    return str;
  }

  function exportAllCsv() {
    const items = sortByDateDesc(records);
    const header = ["날짜", "구분", "카테고리", "금액", "메모"];
    const lines = [header.join(",")];
    for (let i = 0; i < items.length; i += 1) {
      const r = items[i];
      lines.push([
        escapeCsvField(r.date),
        escapeCsvField(r.type === "income" ? "수입" : "지출"),
        escapeCsvField(r.category),
        escapeCsvField(r.amount),
        escapeCsvField(r.memo)
      ].join(","));
    }
    const csvContent = "\uFEFF" + lines.join("\r\n");
    const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "가계부_전체_" + getKstDateParts().ymd + ".csv";
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () {
      URL.revokeObjectURL(url);
    }, 1500);
  }

  function moveMonth(delta) {
    viewMonth += delta;
    if (viewMonth < 1) {
      viewMonth = 12;
      viewYear -= 1;
    } else if (viewMonth > 12) {
      viewMonth = 1;
      viewYear += 1;
    }
    render();
  }

  el.prevMonthBtn.addEventListener("click", function () { moveMonth(-1); });
  el.nextMonthBtn.addEventListener("click", function () { moveMonth(1); });
  el.searchInput.addEventListener("input", render);
  el.exportCsvBtn.addEventListener("click", exportAllCsv);
  el.openAddBtn.addEventListener("click", openAddModal);
  el.typeExpenseBtn.addEventListener("click", function () { setEntryType("expense"); });
  el.typeIncomeBtn.addEventListener("click", function () { setEntryType("income"); });
  el.cancelEntryBtn.addEventListener("click", closeEntryModal);
  el.entryForm.addEventListener("submit", handleSave);
  el.cancelDeleteBtn.addEventListener("click", closeDeleteModal);
  el.confirmDeleteBtn.addEventListener("click", handleConfirmDelete);

  el.entryModal.addEventListener("click", function (e) {
    if (e.target === el.entryModal) closeEntryModal();
  });
  el.confirmModal.addEventListener("click", function (e) {
    if (e.target === el.confirmModal) closeDeleteModal();
  });

  loadRecords();
  render();
})();
</script>
</body>
</html>