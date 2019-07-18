Solongでは、数値を10進数の各桁を一つのByteに保存し、ArrayListで管理している。Solong.javaを参照。
<br>例えば31415という数値だったら、3, 1, 4, 1, 5の順でSolong.valueに保存される。
## Solongの主なメソッドとフィールドの説明
* ArrayList<Byte> value各桁の数値を保存する。
* int getR() valueが表す数値をint型で返す。大きな数値だったらもちろんエラーになる。
* String getValueByString() valueが表す数値をString型で返す。大きな数値でも大丈夫だね。
* ArrayList<Byte> disposeKuriagari(int[]value) 引数のvalueにある数に対し繰り上がり処理を行う。
### disposeKuriagariの説明
足し算の筆算を仮定する。足した結果、例えばその桁の数が24になった場合、一つ左の桁に2を渡し、自分の桁を4にする。
<br>一般化すると、自分の桁の数が __x__ となっていた場合、一つ左の桁に __floor(x/10)__ を加算し自分の桁を __x%10__ にする。
<br>このような処理を __value__ の最も右(最後の要素)から順に実行していき、必要に応じて __value__ よりも左側に桁を新しく作成する。これを __overleft__ とする。
<br>結果として、繰り上がりの結果の桁は __overleft[begin]__ ~ __overleft[end]__ ~ __value[0]__ ~ __value[end]__ となるため、これを結合すればよい。