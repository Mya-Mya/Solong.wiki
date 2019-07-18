Solongでは、数値を10進数の各桁を一つのByteに保存し、ArrayListで管理している。Solong.javaを参照。
<br>例えば31415という数値だったら、3, 1, 4, 1, 5の順でSolong.valueに保存される。
## Solongの主なメソッドとフィールドの説明
* ArrayList<Byte> value各桁の数値を保存する。
* int getR() valueが表す数値をint型で返す。大きな数値だったらもちろんエラーになる。
* String getValueByString() valueが表す数値をString型で返す。大きな数値でも大丈夫だね。
* ArrayList<Byte> disposeKuriagari(int[]value) 引数のvalueにある数に対し繰り上がり処理を行う。