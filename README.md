# 台股研究儀表板 3.0
將 ZIP 解壓縮，把所有檔案（包含 api 目錄）上傳 GitHub repository 根目錄。Vercel → Add New Project → Import → Framework Preset: Other → Deploy。不要將 output directory 指向其他目錄。不需要 API 金鑰。不能以雙擊 index.html 的方式使用 API。本機可用 npx vercel dev。

資料來源：TWSE OpenAPI 上市公司基本資料、分類損益表、每日重大訊息；TWSE STOCK_DAY；MOPS 歷史月營收 HTML（Big5，國內及外國公司）。歷史股價取最近六個曆月（含本月），另取兩月供布林通道暖機；月營收取最近六個已結束月份，尚未公告或請求失敗顯示錯誤。產業比較使用官方產業代碼，未進行排名。金融業毛利率不一定適用。EPS 採原始財報口徑，不將累計值宣稱單季。新聞區自動整理官方每日重大訊息，另提供外部新聞搜尋連結，不會自動擷取媒體報導。PDF 使用瀏覽器列印另存 PDF。上市公司清單不包含 ETF、權證、上櫃。未執行真實 Vercel 部署或端到端連線測試；證交所可能限制雲端 IP、變更欄位或回傳格式；各區揭露錯誤，不填入假資料。
