Roboconf 是一套專門為 SITCON 各活動籌備所開發的系統。

功能包含：
- 工作人員管理：邀請、權限、個人資料編輯、資料匯出
- 靜態文件：可以使用 markdown 編輯的靜態文件，並且有資料夾的組織，並且可以針對每個資料夾設定權限
- 議題追蹤：issue tracker, tag, 到期日
- 通知系統：可以寄送 email 和 SMS
- RESTful API: 可以查詢工作人員群組、檢視工作人員的公開資料
- OAuth Provider: 可以在 `/o/applications` 新增 OAuth client 目前此功能主要是給投稿系統使用

以上功能包含在 `master` branch

另外有 `cfp` branch （開發中的是 `cfp-dev` ），額外維護投稿系統，功能包含：
- 投稿者帳號：email 驗證註冊、編輯個人資料、匯出，除了註冊功能，其他等同 `master` 的工作人員管理
- 投稿：全半形字數檢查、附件上傳
- 評分：有評分權限者可以對稿件評分，並有評分、排名自動計算功能
- 稿件狀態：入選、落選、審查中、待編輯
- 議程管理：會議廳、活動、議程、時段可在 Django 後臺編輯、互相關聯
- RESTful API: 顯示入選的議程、各時段活動資料、講者資料
- OAuth Client: 透過 SITCON OAuth （行政系統）登入的使用者具有工作人員身份，自動加入具有評分權限的群組

`camp` branch 維護夏令營專用行政系統，功能均已 backport 回 `master` ，但 `master` 的新功能沒有 backport 回 `camp` ，未來待處理。