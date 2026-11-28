# 比賽項目學生報名專業及後序管理計劃
>我們這個專案是要做申請數學比賽學生輸入個人成績的功能。
>將在google form、google sheet、google drive運作，要寫在google apps script中。

## 需要的google sheet ID
- 全校學生：1msJqb0srE0aIuwykdY9c8mhGIKT21gkxGtskbtszK54
    -欄位：class	classID	studentID	EngName	ChnName	Gender

## 初始計畫3個頁面：
1. 比賽輸入頁面：
- 輸入欄位：
    - 比赛名称competition：textbox
    - 日期：date picker
    - 開始时间：time picker
    - 結束時間：time picker
    - 主办单位：textbox
    - 成绩公布日期：date picker或"待公佈"

2. 學生報名頁面：
- 歡迎詞：提取chrome的email，比對相應的"全校學生.studentID"，顯示學生資料。目的是讓學生知道有沒有使用別人的email登入。
- 輸入欄位：
    - 时间戳记
    - 报名比赛：select box，選取項目1的比賽名稱。
    - 邮箱
    - 中文姓名
    - 英文姓名（全大写）
    - 学号	班级（全大写）
    - 身份证号码（例：123456-12-1234）
    - 电话号码（例：012-1234567）
    - 缴费证明
    

3. 管理頁面：
- 在後期跟進，輸入學生每一場比賽的成績。
- 要管理每個比賽的得獎等級。



