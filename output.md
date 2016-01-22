### 概要

カスタマージャーにを実装するにあたり、<br>
CVへの流入経路（LP）を特定するにあたりUIDを使用するが、<br>
LPにアクセスする際に、UIDを取得できるケースはあまりないことが想定されます。<br>
そのため、LPアクセス時に一意のキーとなる文字列（cookie）をブラウザに食わせる<br>
必要があります。<br>
本資料では、cookieに関する仕様をまとめます。<br>

### イメージ図

### 詳細

#### LPで発行するCookieの仕様
| 項目        | 値           | 備考  |
|:-------------:|:------------- | -----:|
| name      | mstid|  |
| expires      | 現在+90日のDate |   |
| value | [こちらを参照](https://github.com/accgetter/Markdown/wiki/Home/_edit#ruby-%E3%81%A7%E6%9B%B8%E3%81%84%E3%81%9F%E5%A0%B4%E5%90%88%E4%BB%A5%E4%B8%8B%E3%81%AE%E3%82%88%E3%81%86%E3%81%AA%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8) |   |
| domain | 任意でお願い致します。 |   |
| path | 任意でお願い致します。 |   |

##### ruby で書いた場合以下のようなイメージ
```
seed            = 'thisismstidSecretSeedString20160122MadeByNohara'
uid             = Digest::MD5.hexdigest('1fd4319260779c123f694ug422f6ab98' + seed)
remoteip        = '192.1.2.3' #request.ip
time            = Time.parse(Time.now.to_s).to_i.to_s + Time.now.usec.to_s
mstid_base      = "#{remoteip}@#{time}"
md5             = Digest::MD5.hexdigest(mstid_base + seed)
mstid           = "#{mstid_base}|#{md5}|#{uid}"
cookies[:mstid] = { :value => mstid, :expires => 90.days.from_now, :domain => "sunshine-web01.ep.mediba.jp", :path => "/"}
```
* MD5にてハッシュした文字列を使用
* フォーマット<br>
  ハッシュ前のキー+"|"+ハッシュされたキー+"|"+ハッシュしたuid