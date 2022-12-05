# 概要

ふじわらはじめAPI の /list エンドポイントの情報を取得、リクエストするクラスになります。

## コード例

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/list?type=music`

```java
import hajimeapi4j.api.endpoint.ListEndPoint;  
import hajimeapi4j.internal.builder.ListEndPointBuilder;  
import hajimeapi4j.util.enums.ListParameter.Type;  
import java.util.List;  
import java.util.concurrent.CompletableFuture;  
  
class AllMusicList {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    ListEndPointBuilder builder = ListEndPointBuilder.createFor(Type.MUSIC);  
  
    // 同期的に情報を取得する場合  
    List<ListEndPoint> responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的に情報を取得する場合  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/list?type=music&search=器&limit=1`

```java
import hajimeapi4j.api.endpoint.ListEndPoint;  
import hajimeapi4j.internal.builder.ListEndPointBuilder;  
import hajimeapi4j.util.enums.ListParameter.Type;  
import java.util.List;  
import java.util.concurrent.CompletableFuture;  
  
class SearchMusicList {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    ListEndPointBuilder builder = ListEndPointBuilder.createFor(Type.MUSIC);  
  
    // パラメータを設定  
    builder  
        .setSearch("器") // 「器」を含む楽曲を検索  
        .setLimit(1); // 1件のみ取得  
  
    // 同期的にリクエストを送信  
    List<ListEndPoint> responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/list?type=live&search=Funky Dancing`

```java
import hajimeapi4j.api.endpoint.ListEndPoint;  
import hajimeapi4j.internal.builder.ListEndPointBuilder;  
import hajimeapi4j.util.enums.ListParameter.Type;  
import java.util.List;  
import java.util.concurrent.CompletableFuture;  
  
class LiveWithSearchList {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    ListEndPointBuilder builder = ListEndPointBuilder.createFor(Type.LIVE);  
  
    // パラメータを設定  
    builder  
        .setSearch("Funky Dancing"); // タイトルに「Funky Dancing」が含まれるライブのみを取得  
  
    // 同期的にリクエストを送信  
    List<ListEndPoint> responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v2.1/list?type=idol&production=765`

```java
import hajimeapi4j.api.endpoint.ListEndPoint;  
import hajimeapi4j.internal.builder.ListEndPointBuilder;  
import hajimeapi4j.util.enums.ListParameter.Production;  
import hajimeapi4j.util.enums.ListParameter.Type;  
import java.util.List;  
import java.util.concurrent.CompletableFuture;  
  
class Scratch {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    ListEndPointBuilder builder = ListEndPointBuilder.createFor(Type.IDOL);  
  
    // パラメータを設定  
    builder  
        .setProduction(Production.NAMCO_ALL_STARS); // 765プロダクションに所属するアイドルのみを取得  
  
    // 同期的にリクエストを送信  
    List<ListEndPoint> responseSync = builder.build().complete();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().submit();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```


## リクエストの送信

ビルダークラスのインスタンス作成時に、送信する`type`パラメータを指定する形となります。（この情報は指定必須です）

```java
ListEndPointBuilder builder = ListEndPointBuilder.createFor(/*指定する type パラメータ*/)
```

その他、任意で指定可能なパラメータについては、`builder`インスタンスのセッターで指定が可能です。

```java
// 出力する上限を設定
builder.setLimit(10);

// 楽曲の種類で絞込設定
builder.setMusicType(ListParameter.MusicType.CINDERELLA_GIRLS, ListParameter.MusicType.SIDEM);
```

上記は一例です。
全てのセッターについては javadoc を参照ください。

### 必須パラメータについて

#### type パラメータ

**設定方法**

*上記を参照してください*

list エンドポイントは以下の `type`パラメータが指定可能となっており、ラッパー内の対応は以下の通りです。

| パラメータ文字列 | ラッパー内列挙での対応 |
| :--: | :--: |
| music | ListParameter.Type.MUSIC |
| live | ListParameter.Type.LIVE |
| idol | ListParameter.Type.IDOL |
| lyrics | ListParameter.Type.LYRICS|
| composer | ListParameter.Type.COMPOSER|
| arrange | ListParameter.Type.ARRANGE |
|disc | ListParameter.Type.DISC |
|cv | ListParameter.Type.CV|

*注意*

パラメータ文字列を直接`createFor`に指定することもできますが、意図しないURIを生成してしまう恐れがあるため、上記の列挙を使用することを強く推奨します。

### 各種任意パラメータについて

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
builder.setMusicType( /* ListParameter.MusicType内の列挙 */)
```

「シンデレラガールズ楽曲」、「シャイニーカラーズ楽曲」など、楽曲種類の絞り込みを設定します。

このパラメータは `type` に `music` を指定した場合のみ指定することができます。

その他は `UnsupportedOperationException` がスローされます。

指定をしない場合は 全ての楽曲が出力されます。

このパラメータは複数指定が可能です。
（可変長引数として列挙を受け入れます。）

指定できる値と列挙との対応は以下の通りです。

| 値 | 列挙での対応 | 簡易説明|
| :--: | :--: | :--:|
| cg | ListParameter.MusicType.CINDERELLA_GIRLS | シンデレラガールズ楽曲|
| ml | ListParameter.MusicType.MILLION_LIVE| ミリオンライブ楽曲|
| sc | ListParameter.MusicType.SHINY_COLORS| シャイニーカラーズ楽曲
| as | ListParameter.MusicType.NAMCO_ALL_STARS| 765オールスターズ楽曲
|joint|ListParameter.MusicType.JOINT| 合同楽曲|
|cover|ListParameter.MusicType.COVER|カバー曲|
|remix|ListParameter.MusicType.REMIX|リミックス楽曲|
|sidem|ListParameter.MusicType.SIDEM|SideM楽曲|

#### orderby パラメータ

**設定方法**

```java
builder.setOrderBy(/* ListParameter.OrderBy内の列挙 */)
```

出力をソートする際、基準とするアイテムを指定します。

このパラメータは `type` に指定したものによって指定できるものが異なります。ご注意ください。

指定しない場合は `日付` が基準となります。

指定できる値と列挙との対応は以下の通りです。

|値|列挙での対応|簡易説明| 指定できるListParameter.Type|
|:--:|:--:|:--:| :--:|
|title|ListParameter.OrderBy.TITLE| タイトル、楽曲名を基準| ListParameter.Type.MUSIC のみ|
|date|ListParameter.OrderBy.DATE|日付を基準| ListParameter.Type.MUSIC のみ|
|rand|ListParameter.OrderBy.RAND|ランダム| ListParameter.Type.MUSIC のみ|
|name| ListParameter.OrderBy.NAME| 名前を基準| ListParameter.Type.MUSIC `以外の全て`|
|count| ListParameter.OrderBy.COUNT| 出演回数、携わった楽曲数を基準| ListParameter.Type.MUSIC `以外の全て`|

*注意*

`ListParameter.Type.LIVE` を指定した場合のソート基準は日付固定となります。

#### order パラメータ

**設定方法**

```java
builder.setOrder(/* ListParameter.Order内の列挙 */)
```

出力ソートの降順、昇順を指定します。

指定しなかった場合は 降順 となります

指定できる値と列挙との対応は以下の通りです。

|値|列挙内での対応|簡易説明|
|:--:|:--:|:--:|
|asc|ListParameter.Order.ASCENDING|昇順|
|desc|ListParameter.Order.DESCENDING|降順|

#### search パラメータ

**設定方法**

```java
builder.setSearch(/*検索キーワード*/)
```

検索キーワードを設定します。

指定しなかった場合は全ての情報が出力されます。

このパラメータではURIに変換するうえで内部的にURLエンコードをしてパラメータとしています。

#### production パラメータ

**設定方法**

```java
builder.setProduction(/* ListParameter.Production内の */)
```

`type`に`ListParameter.Type.IDOL`を指定した場合のアイドルのプロダクションを指定します。

このパラメータは複数指定可能です

指定しなかった場合は全てのプロダクションアイドルが出力されます。

指定できる値と列挙との対応は以下の通りです。

|値|列挙との対応|簡易説明|
|:--:|:--:|:--:|
|cg|ListParameter.Production.CINDERELLA_GIRLS|346プロダクション所属アイドル|
|765|ListParameter.Production.NAMCO_PRODUCTION|765プロダクション所属アイドル|
|sc|ListParameter.Production.SHINY_COLORS|283プロダクション所属アイドル|
|315|ListParameter.Production.SIDEM_315_PRODUCTION|315プロダクション所属アイドル|

