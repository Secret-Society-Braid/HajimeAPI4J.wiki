# 概要

ふじわらはじめAPIの /tax エンドポイントの情報を取得、リクエストするクラスになります。

## コード例

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/tax?id=1665`

```java
import hajimeapi4j.api.endpoint.TaxEndPoint;  
import hajimeapi4j.internal.builder.TaxEndPointBuilder;  
import java.util.concurrent.CompletableFuture;  
  
class TaxWithId {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    TaxEndPointBuilder builder = TaxEndPointBuilder.createWithId(1665);  
  
    // 同期的にリクエストを送信  
    TaxEndPoint responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    System.out.println(responseSync);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<TaxEndPoint> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/tax?idol_name=春日未来&music_type=joint,cg`

```java
import hajimeapi4j.api.endpoint.TaxEndPoint;  
import hajimeapi4j.internal.builder.TaxEndPointBuilder;  
import hajimeapi4j.util.enums.TaxParameter.MusicType;  
import java.util.concurrent.CompletableFuture;  
  
class TaxWithId {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    TaxEndPointBuilder builder = TaxEndPointBuilder.createWithIdolName("春日未来");  
  
    // パラメータを設定  
    builder  
        .setMusicType(MusicType.JOINT, MusicType.CINDERELLA_GIRLS); // 合同楽曲、シンデレラ曲を取得  
  
    // 同期的にリクエストを送信  
    TaxEndPoint responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    System.out.println(responseSync);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<TaxEndPoint> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

## リクエストの送信

ビルダークラスのインスタンス作成時に、`id`, `idol_name`, `unit_name`, `live_date`いずれかを指定してインスタンスを作成できるようになっています。

### 必須パラメータについて

`id`, `idol_name`, `unit_name`, `live_date`いずれかが必須指定となっています。

`TaxEndPointBuilder`ではインスタンスの作成時にどれかを必ず指定して作成するような仕組みとしています。

#### id パラメータ

**設定方法**

```java
TaxEndPointBuilder builder = TaxEndPointBuilder.createWithId(/* 自然数 */)
```

楽曲DB様の方で割り振られているIDを指定してインスタンスを作成します。

ID直接指定の際は、`/list`エンドポイントにて取得できる情報から`fromAPI()`を呼び出すことで同じインスタンスを作成することができるため、そちらの利用も推奨です。

#### idol_name パラメータ

**設定方法**

```java
TaxEndPointBuilder builder = TaxEndPointBuilder.createWithIdolName(/* アイドル名 */)
```

アイドル名を指定してインスタンスを作成します。（完全一致）

アイドル名の苗字と名前の間にはスペースは必要ありません。

#### unit_name パラメータ

**設定方法**

```java
TaxEndPointBuilder builder = TaxEndPointBuilder.createUnitName(/* ユニット名 */)
```

ユニット名を指定してインスタンスを作成します。（完全一致）

DB内ではユニット名は平仮名表記、漢字表記、ローマ字表記、英語表記などが入り混じっているようですので、`tax`エンドポイントにて完全一致を使用することは推奨されていません。

#### live_date パラメータ

**設定方法**

```java
TaxEndPointBuilder builder = TaxEndPointBuilder.createWithLiveDate(/* ライブの開催日付 (yyyy-mm-dd) *)
```

ライブの開催日付を指定してインスタンスを作成します。（完全一致）

[[unit_name パラメータ]]と同じく、完全一致を使用することは推奨されていません。

こちらではURLスキームの「`https://fujiwarahaji.me/live/`」以降のスラッグと呼ばれる部分からデータを取得しているため、取得結果が完全でない、同じ日付に開催された複数のライブを正常に取得できない可能性があります。

### 各種任意パラメータについて

ビルダークラスのインスタンスから`setter`を使用することで指定することができます。

#### limit パラメータ

**設定方法**

```java
builder.setLimit(/* 自然数 */)
```

データ出力の際に出力する総数に上限を設定します。

指定しない場合は全てのデータを出力します。

ここで上限を設定した場合、レスポンスの `size()` の値と一致します。

*注意*

あくまでも上限を設定するのみであり、ページネーションなどは対応もしくは実装されていませんのでご注意ください。

#### music_type パラメータ

**設定方法**

```java
builder.setMusicType( /* TaxParameter.MusicType内の列挙 */)
```

「シンデレラガールズ楽曲」、「シャイニーカラーズ楽曲」など、楽曲種類の絞り込みを設定します。

指定をしない場合は 全ての楽曲が出力されます。

このパラメータは複数指定が可能です。
（可変長引数として列挙を受け入れます。）

指定できる値と列挙との対応は以下の通りです。

| 値 | 列挙での対応 | 簡易説明|
| :--: | :--: | :--:|
| cg | TaxParameter.MusicType.CINDERELLA_GIRLS | シンデレラガールズ楽曲|
| ml | TaxParameter.MusicType.MILLION_LIVE| ミリオンライブ楽曲|
| sc | TaxParameter.MusicType.SHINY_COLORS| シャイニーカラーズ楽曲
| as | TaxParameter.MusicType.NAMCO_ALL_STARS| 765オールスターズ楽曲
|joint|TaxParameter.MusicType.JOINT| 合同楽曲|
|cover|TaxParameter.MusicType.COVER|カバー曲|
|remix|TaxParameter.MusicType.REMIX|リミックス楽曲|
|sidem|TaxParameter.MusicType.SIDEM|SideM楽曲|

#### orderby パラメータ

**設定方法**

```java
builder.setOrderBy(/* TaxParameter.OrderBy内の列挙 */)
```

出力をソートする際、基準とするアイテムを指定します。

このパラメータは `type` に指定したものによって指定できるものが異なります。ご注意ください。

指定しない場合は `名前` が基準となります。

指定できる値と列挙との対応は以下の通りです。

|値|列挙での対応|簡易説明|
|:--:|:--:|:--:|
|date|TaxParameter.OrderBy.DATE|日付を基準|
|rand|TaxParameter.OrderBy.RAND|ランダム|
|name| TaxParameter.OrderBy.NAME| 名前を基準|

#### order パラメータ

**設定方法**

```java
builder.setOrder(/* TaxParameter.Order内の列挙 */)
```

出力ソートの降順、昇順を指定します。

指定しなかった場合は 降順 となります

指定できる値と列挙との対応は以下の通りです。

|値|列挙内での対応|簡易説明|
|:--:|:--:|:--:|
|asc|TaxParameter.Order.ASCENDING|昇順|
|desc|TaxParameter.Order.DESCENDING|降順|
