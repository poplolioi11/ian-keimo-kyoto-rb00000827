# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、21 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。正文保留混寫漢字、片假名及直寫反復記號。題署、家族稱呼欄表、版心定位、藏印和可辨的小字註記分開處理。

本機古籍 OCR 於 21 幅中產生 20 幅候選收據。所有影幅均回圖覆核，包括沒有正文的封套及封底。合字、反復記號與細小旁注按原圖處理。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 21 canvases were inspected against the source images with AI assistance. Local historical OCR produced candidate receipts on 20 of 21 canvases. Image review included the binding and uninscribed surfaces and checked written contractions, repetition signs and small annotations. The text preserves kanji, katakana and vertical repetition signs. Title statements, terms arranged in tables, folio labels, seals and discernible small annotations are recorded separately. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000827) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000827/manifest.json)
