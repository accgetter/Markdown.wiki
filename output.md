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
| value | [ruby実装イメージを参照] |   |
| domain | 任意でお願い致します。 |   |
| path | 任意でお願い致します。 |   |

##### ruby実装イメージ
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
  ```ハッシュ前のキー+"|"+ハッシュされたキー+"|"+ハッシュしたuid```