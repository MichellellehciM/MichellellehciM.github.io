---
title: 用 localStorage 保留填到一半的表單，並讓使用者選擇是否還原
description: 誤關分頁、重新整理、登入逾時，表單內容全部消失？本篇用 React + TypeScript 實作「表單草稿」功能：自動暫存到 localStorage、重新打開時讓使用者決定要不要還原，並整理實務上最常踩的 5 個坑。
slug: react-form-draft-localstorage
date: 2026-12-21 10:00:00+0800
image: localstorage-form-draft.png
categories:
  - 前端開發
  - 程式設計
tags:
  - React
  - TypeScript
  - localStorage
  - 表單
---

> **適用對象**：會寫 React，但還沒實作過表單草稿功能的工程師  
> **技術棧**：React + TypeScript + 瀏覽器內建 Web Storage API  
> **情境範例**：後台管理系統的「活動報名表」

---

## 為什麼需要做這件事？

想像一下這個畫面：營運同事在後台打開「活動報名表」，聯絡人、Email、人數、飲食需求、備註……一欄一欄慢慢填。填到一半去回個訊息，回來不小心按到 `Ctrl + W`；或是填太久，系統登入逾時把人踢回登入頁。

**重新打開之後，表單一片空白。**

這種事發生一次，使用者就會開始不信任這個系統，之後填表單都會先在記事本打一份再貼上。我們可以用瀏覽器內建的 `localStorage`，在使用者打字的同時默默幫他存一份草稿。

### 為什麼不直接自動填回去？

最直覺的做法是：一打開表單就把草稿自動塞回欄位。但這樣其實很危險：

- **使用者會搞混資料來源**：畫面上看到的內容，到底是後端最新的資料，還是自己三天前沒送出的草稿？
- **可能不小心蓋掉別人的修改**：編輯模式下，如果同事在這段期間已經更新過這筆資料，自動填回的舊草稿會讓使用者在不知情的情況下把同事的修改蓋掉。
- **使用者可能根本不想要了**：也許他當初就是故意關掉，不打算送出。

所以這篇採用的設計是：**重新打開時顯示一條提示列，讓使用者自己決定要「還原」還是「捨棄」**。

---

## 方案比較：為什麼選 localStorage？

| 比較項目 | `localStorage` | `sessionStorage` | 存回後端資料庫 |
| :--- | :--- | :--- | :--- |
| **生命週期** | 永久（直到手動清除） | 關掉分頁就消失 | 永久 |
| **容量上限** | 通常約 5 MB | 通常約 5 MB | 依資料庫規劃 |
| **跨分頁 / 跨瀏覽器** | 僅限同瀏覽器同源 | 僅限當前分頁 | 可跨裝置同步 |
| **開發與維護成本** | 低（純前端） | 低（純前端） | 高（需 API 與資料表） |
| **適用情境** | 防手滑的暫存草稿 | 單次流程暫存 | 正式草稿 / 需含附件 |

`sessionStorage` 最大的問題是**關掉分頁就消失**，而「誤關分頁」正好是我們最想處理的情境，所以直接出局。

存回後端當然最完整，但要開 API、設計資料表、處理權限，成本高很多。

**小結**：如果你的目標是「防手滑」，也就是同一個人、同一台電腦、同一個瀏覽器，不小心關掉之後能找回來，而且表單內容主要是文字、數字這類小資料，那 `localStorage` 是 CP 值最高的解法。不用改後端，一個前端工程師半天就能做完。

---

## 逐步實作（TypeScript + 純 React）

整個功能拆成四個檔案：

| 檔案 | 負責什麼 |
| :--- | :--- |
| `draftTypes.ts` | 草稿的型別與 Key 命名規則 |
| `formDraftStorage.ts` | 安全地讀寫 `localStorage` |
| `useFormDraft.ts` | 共用 Hook：偵測、自動儲存、還原、清除 |
| `EventRegistrationForm.tsx` | 實際的表單元件 |

### Step 1：定義 Key 命名規則與草稿資料結構

**Key 命名規則**：`draft:{formName}:{recordId}`

- **新增**資料時還沒有 ID，就用 `new`：`draft:event-registration:new`
- **編輯**既有資料時用資料 ID：`draft:event-registration:42`

這樣「新增中的草稿」和「編輯第 42 筆的草稿」就不會互相打架。統一用 `draft:` 開頭，之後要批次清理也很方便。

**資料結構**除了表單內容 `data`，還多存兩個欄位：

- `version`：**開始編輯時**後端資料的版本（通常就是 `updatedAt`），之後用來判斷「資料是不是已經被別人改過」
- `savedAt`：草稿儲存時間，用來顯示「你有一份 xx 時間的草稿」，也用來清理過期草稿

```ts
// draftTypes.ts
/** 存進 localStorage 的草稿格式 */
export interface DraftPayload<T> {
  /** 表單欄位內容（只放可以被 JSON 序列化的值） */
  data: T;
  /** 開始編輯時，後端資料的版本（例如 updatedAt）；新增模式沒有版本，所以是 null */
  version: string | null;
  /** 草稿儲存時間（毫秒時間戳），用來判斷草稿是否太舊、該清掉 */
  savedAt: number;
}

interface DraftKeyOptions {
  /** 表單名稱，例如 'event-registration' */
  formName: string;
  /** 編輯既有資料時傳資料 ID；新增時不傳 */
  recordId?: string | number | null;
  /** 共用電腦情境下用來隔離不同帳號的草稿 */
  userId?: string | number | null;
}

export const DRAFT_PREFIX = 'draft:';

/**
 * 產生草稿 Key
 * - 新增：draft:event-registration:new
 * - 編輯：draft:event-registration:42
 * - 加上帳號：draft:u7:event-registration:42
 */
export function getDraftKey({ formName, recordId, userId }: DraftKeyOptions): string {
  const idPart = recordId ?? 'new';
  const userPart = userId != null ? `u${userId}:` : '';
  return `${DRAFT_PREFIX}${userPart}${formName}:${idPart}`;
}
```

> 型別用泛型 `DraftPayload<T>`，讓每張表單都能帶入自己的欄位型別，全程不需要 `any`。

### Step 2：封裝安全的 localStorage 讀寫工具

直接呼叫 `localStorage.setItem()` 看起來很簡單，但它其實**會丟錯**：

- 容量滿了會丟 `QuotaExceededError`
- 有些瀏覽器的隱私模式或公司電腦的安全政策，會讓 `localStorage` 整個不能用，連讀取都會丟錯
- `JSON.parse()` 遇到壞掉的字串也會丟錯

只要有一個沒接住，整個 React 元件就會白屏。草稿只是「加分功能」，**絕對不能因為它讓表單本身壞掉**。所以我們把所有操作包成永遠不會丟錯的函式：

```ts
// formDraftStorage.ts
import { DRAFT_PREFIX, type DraftPayload } from './draftTypes';

/** 執行期檢查：讀出來的東西長得像不像草稿 */
function isDraftPayload(value: unknown): value is DraftPayload<unknown> {
  if (typeof value !== 'object' || value === null) return false;
  const candidate = value as Record<string, unknown>;
  return (
    'data' in candidate &&
    typeof candidate.savedAt === 'number' &&
    (typeof candidate.version === 'string' || candidate.version === null)
  );
}

function isQuotaExceededError(error: unknown): boolean {
  return (
    error instanceof DOMException &&
    // Firefox 舊版用的是 NS_ERROR_DOM_QUOTA_REACHED
    (error.name === 'QuotaExceededError' || error.name === 'NS_ERROR_DOM_QUOTA_REACHED')
  );
}

/** 讀取草稿；沒有、讀不到或資料損壞都回傳 null，絕不丟錯 */
export function loadDraft<T>(key: string): DraftPayload<T> | null {
  let raw: string | null;
  try {
    raw = window.localStorage.getItem(key);
  } catch {
    // 某些瀏覽器的隱私模式或被停用的 storage，連讀取都會丟錯
    return null;
  }
  if (raw === null) return null;

  try {
    const parsed: unknown = JSON.parse(raw);
    if (!isDraftPayload(parsed)) {
      removeDraft(key);
      return null;
    }
    // 這裡只驗證了外層結構，data 的內容由呼叫端保證型別一致
    return parsed as DraftPayload<T>;
  } catch {
    // JSON 壞掉：留著也沒用，直接清掉
    removeDraft(key);
    return null;
  }
}

/** 寫入草稿；成功回傳 true，失敗（容量滿、storage 被停用）回傳 false */
export function saveDraft<T>(key: string, data: T, version: string | null): boolean {
  const payload: DraftPayload<T> = { data, version, savedAt: Date.now() };
  try {
    window.localStorage.setItem(key, JSON.stringify(payload));
    return true;
  } catch (error) {
    if (isQuotaExceededError(error)) {
      console.warn(`[formDraft] localStorage 已滿，草稿「${key}」沒有存進去`);
    }
    return false;
  }
}

/** 刪除草稿 */
export function removeDraft(key: string): void {
  try {
    window.localStorage.removeItem(key);
  } catch {
    // 刪不掉也不影響畫面，忽略即可
  }
}

const SEVEN_DAYS = 7 * 24 * 60 * 60 * 1000;

/** 清掉超過 maxAge 的草稿，建議在 App 啟動時呼叫一次 */
export function cleanupExpiredDrafts(maxAge: number = SEVEN_DAYS): void {
  const now = Date.now();
  const expiredKeys: string[] = [];
  try {
    for (let i = 0; i < window.localStorage.length; i += 1) {
      const key = window.localStorage.key(i);
      if (!key || !key.startsWith(DRAFT_PREFIX)) continue;
      const draft = loadDraft<unknown>(key);
      if (draft && now - draft.savedAt > maxAge) expiredKeys.push(key);
    }
  } catch {
    return;
  }
  // 先收集再刪，避免邊跑迴圈邊刪造成 index 位移
  expiredKeys.forEach(removeDraft);
}
```

#### 關於檔案（File / FileList）

`File` 物件是二進位資料，`JSON.stringify()` 遇到它只會得到一個空物件 `{}`：

```ts
JSON.stringify({ attachment: new File(['hello'], 'a.txt') });
// '{"attachment":{}}'  ← 檔案內容完全不見了
```

雖然技術上可以轉成 Base64 字串硬塞進去，但一張照片動輒幾 MB，很快就會撐爆 5 MB 的上限。比較實際的做法是：**附件不進草稿**，把它放在另一個 state，並在 UI 上明確提醒使用者「還原後需要重新選擇附件」。Step 4 會示範。

### Step 3：撰寫共用的 React Hook（`useFormDraft.ts`）

> **Debounce（防抖動）**：使用者連續操作時先不執行，等他「停下來」一段時間後才執行一次。

如果每打一個字就寫一次 `localStorage`，打一句話就要寫幾十次，很浪費。加上 Debounce 之後，只有在使用者停頓約 0.5 秒時才寫入一次。

這個 Hook 的核心邏輯：

1. **掛載時**檢查有沒有既有草稿，並比對 `version` 判斷是否過期
2. 表單變動後**停頓約 0.5 秒**（Debounce）才寫入 `localStorage`
3. 監聽 `beforeunload`，**離開分頁前補存**最後一次（不然最後 0.5 秒內打的字會不見）
4. 提供 `restoreDraft()`、`discardDraft()`、`clearDraft()` 三個操作方法

```ts
// useFormDraft.ts
import { useCallback, useEffect, useRef, useState } from 'react';
import type { DraftPayload } from './draftTypes';
import { loadDraft, removeDraft, saveDraft } from './formDraftStorage';

interface UseFormDraftOptions<T> {
  /** getDraftKey() 產生的 Key */
  key: string;
  /** 目前的表單值（只放可序列化的欄位） */
  values: T;
  /** 目前後端資料的版本（updatedAt）；新增模式傳 null */
  version: string | null;
  /** 使用者按「還原」時，把草稿內容套回表單 */
  onRestore: (data: T) => void;
  /** 資料還沒載入完成時傳 false，避免把「空白表單」當成草稿存起來 */
  enabled?: boolean;
  /** 停頓多久才寫入，預設 500ms */
  delay?: number;
}

interface UseFormDraftResult<T> {
  /** 偵測到、但使用者還沒決定要不要還原的草稿 */
  pendingDraft: DraftPayload<T> | null;
  /** 草稿的版本和目前後端資料不同（資料已被其他人更新） */
  isOutdated: boolean;
  /** 還原草稿 */
  restoreDraft: () => void;
  /** 捨棄草稿，以目前畫面上的資料為準 */
  discardDraft: () => void;
  /** 送出成功或按「取消」時呼叫：刪掉草稿並停止這次的補存 */
  clearDraft: () => void;
}

export function useFormDraft<T>({
  key,
  values,
  version,
  onRestore,
  enabled = true,
  delay = 500,
}: UseFormDraftOptions<T>): UseFormDraftResult<T> {
  const [pendingDraft, setPendingDraft] = useState<DraftPayload<T> | null>(null);
  // ready = 使用者已經處理完草稿（或根本沒有草稿），可以開始自動儲存
  const [ready, setReady] = useState(false);

  // 用 ref 存最新值，讓 beforeunload 這類事件拿到的不是舊的 closure
  const valuesRef = useRef(values);
  const versionRef = useRef(version);
  useEffect(() => {
    valuesRef.current = values;
    versionRef.current = version;
  });

  // baseline = 「最後一次已經存好（或不需要存）」的內容，用來判斷有沒有新的變動
  const baselineRef = useRef('');
  const timerRef = useRef<number | undefined>(undefined);

  // 1. 掛載（或 key 改變）時檢查有沒有草稿
  useEffect(() => {
    if (!enabled) return;
    const draft = loadDraft<T>(key);
    if (draft) {
      setPendingDraft(draft);
      setReady(false); // 先等使用者決定，不然自動儲存會把草稿蓋掉
    } else {
      setPendingDraft(null);
      baselineRef.current = JSON.stringify(valuesRef.current);
      setReady(true);
    }
  }, [key, enabled]);

  // 立刻把目前內容寫進 localStorage（內容沒變就跳過）
  const flush = useCallback(() => {
    window.clearTimeout(timerRef.current);
    const serialized = JSON.stringify(valuesRef.current);
    if (serialized === baselineRef.current) return;
    if (saveDraft(key, valuesRef.current, versionRef.current)) {
      baselineRef.current = serialized;
    }
  }, [key]);

  // 2. 表單變動後停頓 delay 毫秒才寫入（Debounce）
  useEffect(() => {
    if (!enabled || !ready) return;
    timerRef.current = window.setTimeout(flush, delay);
    return () => window.clearTimeout(timerRef.current);
  }, [values, enabled, ready, delay, flush]);

  // 3. 離開分頁前補存；元件卸載（例如按 X 關閉 Modal）時也補存
  useEffect(() => {
    if (!enabled || !ready) return;
    window.addEventListener('beforeunload', flush);
    return () => {
      window.removeEventListener('beforeunload', flush);
      flush();
    };
  }, [enabled, ready, flush]);

  // 4. 三個操作方法
  const restoreDraft = useCallback(() => {
    if (!pendingDraft) return;
    // 草稿本來就在 localStorage 裡，把它當成 baseline，不用再存一次
    baselineRef.current = JSON.stringify(pendingDraft.data);
    onRestore(pendingDraft.data);
    setPendingDraft(null);
    setReady(true);
  }, [pendingDraft, onRestore]);

  const discardDraft = useCallback(() => {
    removeDraft(key);
    baselineRef.current = JSON.stringify(valuesRef.current);
    setPendingDraft(null);
    setReady(true);
  }, [key]);

  const clearDraft = useCallback(() => {
    window.clearTimeout(timerRef.current);
    removeDraft(key);
    // 把目前內容當成「已處理」，卸載時的補存就不會又把草稿寫回去
    baselineRef.current = JSON.stringify(valuesRef.current);
  }, [key]);

  const isOutdated = pendingDraft !== null && pendingDraft.version !== version;

  return { pendingDraft, isOutdated, restoreDraft, discardDraft, clearDraft };
}
```

有兩個細節特別值得注意：

- **偵測到草稿時，先暫停自動儲存（`ready = false`）**。不然表單一打開，Debounce 就會把「空白的表單」存進去，把使用者還沒決定要不要還原的草稿蓋掉。這是最容易漏掉的 bug。
- **`baselineRef` 用來判斷「真的有改東西才存」**。只是打開表單、什麼都沒動就關掉，不應該產生一份草稿。

### Step 4：整合到「活動報名表」元件

最後把 Hook 接到表單上。重點有三個：

**1. 提示列 UI**：偵測到草稿時顯示「還原」與「捨棄」按鈕；如果 `isOutdated` 為 `true`，再多顯示一行「資料已被其他人更新」的警告。

**2. 生命週期連動**：這是整個功能最需要想清楚的地方。

| 使用者動作 | 草稿怎麼處理 | 原因 |
| :--- | :--- | :--- |
| 送出成功 | `clearDraft()` | 資料已經存進後端，草稿沒用了 |
| 按「取消」 | `clearDraft()` | 使用者明確表示不要這些內容 |
| 按 `X` 關閉 / 誤關分頁 | 保留 | 可能是手滑，下次打開再問他 |
| 送出失敗 | 保留 | 讓使用者稍後再試 |

**3. 附件提醒**：附件放在獨立的 `attachment` state，不進草稿，並在提示列告訴使用者還原後要重新選擇。

```tsx
// EventRegistrationForm.tsx
import { useState, type FormEvent } from 'react';
import { getDraftKey } from './draftTypes';
import { useFormDraft } from './useFormDraft';

type DietaryOption = 'none' | 'vegetarian' | 'vegan';

/** 會存進草稿的欄位：全部都是字串、數字這類可序列化的值 */
interface EventRegistrationValues {
  contactName: string;
  email: string;
  phone: string;
  participants: number;
  dietary: DietaryOption;
  note: string;
}

/** 後端回來的資料 */
interface EventRegistration extends EventRegistrationValues {
  id: number;
  updatedAt: string;
}

interface EventRegistrationFormProps {
  userId: string;
  /** 編輯模式才會有；新增模式不傳 */
  record?: EventRegistration;
  onSubmit: (values: EventRegistrationValues, attachment: File | null) => Promise<void>;
  onClose: () => void;
}

const EMPTY_VALUES: EventRegistrationValues = {
  contactName: '',
  email: '',
  phone: '',
  participants: 1,
  dietary: 'none',
  note: '',
};

function toFormValues(record?: EventRegistration): EventRegistrationValues {
  if (!record) return EMPTY_VALUES;
  const { contactName, email, phone, participants, dietary, note } = record;
  return { contactName, email, phone, participants, dietary, note };
}

function formatTime(timestamp: number): string {
  return new Date(timestamp).toLocaleString('zh-TW');
}

export function EventRegistrationForm({ userId, record, onSubmit, onClose }: EventRegistrationFormProps) {
  const [values, setValues] = useState<EventRegistrationValues>(() => toFormValues(record));
  // File 無法序列化，所以附件放在另一個 state，不進草稿
  const [attachment, setAttachment] = useState<File | null>(null);
  const [submitting, setSubmitting] = useState(false);

  const { pendingDraft, isOutdated, restoreDraft, discardDraft, clearDraft } = useFormDraft({
    key: getDraftKey({ formName: 'event-registration', recordId: record?.id, userId }),
    values,
    version: record?.updatedAt ?? null,
    onRestore: setValues,
  });

  function updateField<K extends keyof EventRegistrationValues>(field: K, value: EventRegistrationValues[K]) {
    setValues((prev) => ({ ...prev, [field]: value }));
  }

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setSubmitting(true);
    try {
      await onSubmit(values, attachment);
      clearDraft(); // 送出成功：草稿已經沒用了
      onClose();
    } catch {
      // 送出失敗：保留草稿，使用者可以稍後再試
      setSubmitting(false);
    }
  }

  function handleCancel() {
    clearDraft(); // 主動取消：使用者明確表示不要這些內容
    onClose();
  }

  return (
    <div className="modal">
      {/* 按 X：只關閉，不清草稿 */}
      <button type="button" className="modal-close" aria-label="關閉" onClick={onClose}>
        ×
      </button>

      {pendingDraft && (
        <div className="draft-banner" role="status">
          <p>你有一份 {formatTime(pendingDraft.savedAt)} 未送出的草稿，要還原嗎？</p>
          {isOutdated && (
            <p className="draft-banner-warning">
              ⚠️ 這筆資料在你存草稿之後已被其他人更新，還原會蓋掉對方的修改，請先確認內容。
            </p>
          )}
          <p className="draft-banner-hint">附件無法存進草稿，還原後需要重新選擇檔案。</p>
          <button type="button" onClick={restoreDraft}>還原</button>
          <button type="button" onClick={discardDraft}>捨棄</button>
        </div>
      )}

      <form onSubmit={handleSubmit}>
        <label>
          聯絡人
          <input value={values.contactName} onChange={(e) => updateField('contactName', e.target.value)} required />
        </label>
        <label>
          Email
          <input type="email" value={values.email} onChange={(e) => updateField('email', e.target.value)} required />
        </label>
        <label>
          電話
          <input type="tel" value={values.phone} onChange={(e) => updateField('phone', e.target.value)} />
        </label>
        <label>
          報名人數
          <input
            type="number"
            min={1}
            value={values.participants}
            onChange={(e) => updateField('participants', Number(e.target.value))}
          />
        </label>
        <label>
          飲食需求
          <select
            value={values.dietary}
            onChange={(e) => updateField('dietary', e.target.value as DietaryOption)}
          >
            <option value="none">無</option>
            <option value="vegetarian">蛋奶素</option>
            <option value="vegan">全素</option>
          </select>
        </label>
        <label>
          備註
          <textarea value={values.note} onChange={(e) => updateField('note', e.target.value)} />
        </label>
        <label>
          附件（不會存進草稿）
          <input type="file" onChange={(e) => setAttachment(e.target.files?.[0] ?? null)} />
        </label>

        <button type="button" onClick={handleCancel}>取消</button>
        <button type="submit" disabled={submitting}>{submitting ? '送出中…' : '送出'}</button>
      </form>
    </div>
  );
}
```

> 如果你的表單在編輯模式需要先打 API 拿資料，記得在資料載入完成前傳 `enabled: false` 給 `useFormDraft`，不然 Hook 會把還沒載入的空白表單當成「使用者的修改」存起來。

---

## 實務上容易踩的 5 個坑

### 1. 資料已被其他人更新（版本衝突）

**情境**：你週一編輯第 42 筆資料到一半關掉了；週二同事把同一筆資料改了；週三你打開表單，按下「還原」，然後送出。同事週二的修改就這樣被你的舊草稿蓋掉了。

**判斷方式**：草稿裡存的 `version` 是「開始編輯時」的 `updatedAt`。重新打開時，拿它和後端目前的 `updatedAt` 比對，不一樣就代表中間有人改過。

這也是為什麼我們堅持「讓使用者選擇」而不是自動填回：至少要讓使用者知道有衝突，自己判斷要不要還原。更嚴謹的做法是在送出時讓後端也檢查一次版本（樂觀鎖），不過那就是後端的工作了。

### 2. 容量上限（約 5 MB）

`localStorage` 每個網域（正確說法是同源）大約只有 5 MB，而且是**整個網站共用**。塞滿之後再寫入會丟出 `QuotaExceededError`。這時候舊的草稿還是可以讀出來還原，但新的內容就存不進去了。

**建議**：

- 每筆草稿都帶 `savedAt`，在 App 啟動時呼叫一次 `cleanupExpiredDrafts()`，清掉超過 7 天的草稿
- 不要把大型資料（圖片 Base64、超長的列表）放進草稿

### 3. JSON 解析失敗

**原因**：瀏覽器資料異常、程式改版後資料格式變了，或是有人打開 DevTools 手動改過內容。

**解法**：`loadDraft()` 裡用 `try...catch` 包住 `JSON.parse()`，解析失敗就**直接刪掉那筆損壞的草稿**並回傳 `null`。壞掉的資料留著沒有任何好處，只會每次打開都報錯一次。

### 4. 多分頁同時編輯同一筆資料

**問題**：使用者在兩個分頁打開同一筆資料，兩邊都在打字。因為 Key 一樣，**後寫入的分頁會蓋掉先寫入的**，最後還原的時候只剩其中一邊的內容。

**建議**：瀏覽器在**其他分頁**修改 `localStorage` 時會觸發 `storage` 事件，可以用它來提醒使用者：

```ts
useEffect(() => {
  function handleStorage(event: StorageEvent) {
    if (event.key === draftKey) {
      alert('這份表單在另一個分頁也被修改了，請注意不要互相覆蓋。');
    }
  }
  window.addEventListener('storage', handleStorage);
  return () => window.removeEventListener('storage', handleStorage);
}, [draftKey]);
```

### 5. 共用電腦與敏感資料

`localStorage` 有兩個特性要特別小心：

- **明碼儲存**：任何能打開 DevTools 的人都看得到，同網域下的任何 JavaScript（包含被 XSS 注入的程式碼）也都讀得到
- **不會自動過期**：使用者登出之後，草稿還是一直留在那台電腦上

**建議**：

- 共用電腦情境下，Key 加入 `userId` 做帳號隔離（我們的 `getDraftKey()` 已經支援），避免 A 同事登入後看到 B 同事的草稿
- 登出時清掉該使用者的所有草稿
- **密碼、Token、身分證字號、信用卡號這類敏感資料，絕對不要寫進草稿**

---

## 什麼情況不適合用這個做法？

`localStorage` 草稿是「防手滑」的輕量方案，下面這些情況請考慮存回後端，或乾脆不要做草稿：

- **需要跨電腦、跨瀏覽器同步**：在公司電腦填一半，回家想用筆電接著填
- **表單包含大量圖片或附件**需要一併保留
- **多人需要同時協作**編輯同一份文件（這需要的是 Google Docs 那種即時協作機制）
- **涉及高機密、金融交易或嚴格稽核要求**的表單：資料不應該以明碼留在使用者的電腦上

---

## 重點整理（開發 Checklist）

- [ ] Key 包含表單名稱與資料 ID（有共用電腦情境建議再加 `userId`）
- [ ] 編輯模式有記錄資料版本（`updatedAt`），用來辨識草稿是否過期
- [ ] 寫入使用 Debounce，並搭配 `beforeunload` 補存
- [ ] 偵測到草稿時，先暫停自動儲存，等使用者決定
- [ ] 所有 `localStorage` 讀寫與 `JSON.parse` 都有包 `try...catch`
- [ ] 明確區分「取消 / 送出（清除草稿）」與「關閉視窗（保留草稿）」
- [ ] 已排除 `File` 等無法序列化的欄位，並在 UI 提示使用者重選附件
- [ ] 不存放密碼、Token 或高敏感個資

做到這幾點，你的表單就不會再因為一次手滑，讓使用者辛苦打的內容全部消失了。🎉
