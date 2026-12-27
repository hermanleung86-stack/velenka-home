# VELENKA 全部資產
part-00, part-01... 依序合併後 base64 解碼：
cat part-* | base64 -d > assets.zip
unzip assets.zip
解壓後 assets/ 放喺 velenka-ui-concepts.html 同層。
