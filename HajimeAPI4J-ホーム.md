Welcome to the HajimeAPI4J wiki!
English version is available [[Home]]

# ようこそ！

このWikiでは [HajimeAPI4J](https://github.com/Secret-Society-Braid/HajimeAPI4J) の使用方法について説明をしています！

参照元である HajimeAPI 様の [APIドキュメント](https://api.fujiwarahaji.me/doc/v2) も併せてご参照ください！

APIの変更点に関する概要をご覧になりたい方は [[バージョンごとの変更点概要]] をご参照ください！

## 対応APIバージョン等

| APIバージョン | 対応するラッパーバージョン | 備考 |
| :--: | :--: | :--: |
| v1 | (v1.0.0, v2.0.7-Experimental) | バグ修正などは対応していません |
| v2.1 | \[v5.x.x.x) | バグ対応、およびセキュリティ対処をいたします。新機能の追加には時間がかかる見通しです。 |
| v3 | \[ v6.0.0.0-Alpha.1, ) | 全てのバグ対応、並びに新機能追加へ対応します。 v5, v6ともに通常の用途で使用可能です。 |


## ざっくりとしたコード例

全てAPI公式ドキュメントに掲載されているURI例をラッパーで表現したものを例として載せています。

各ビルダーでの説明も同様です。

### /List エンドポイント

詳しい説明はこちらから

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/list?type=music`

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
    List<ListEndPoint> responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的に情報を取得する場合  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().handleAsync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/list?type=music&search=器&limit=1`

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
    List<ListEndPoint> responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().handleAsync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/list?type=live&search=Funky Dancing`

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
    List<ListEndPoint> responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().handleASync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/list?type=idol&production=765`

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
    List<ListEndPoint> responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    responseSync.forEach(System.out::println);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<List<ListEndPoint>> responseAsync = builder.build().handleASync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

### /tax エンドポイント

詳しい説明はこちらから

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/tax?id=1665`

```java
import hajimeapi4j.api.endpoint.TaxEndPoint;  
import hajimeapi4j.internal.builder.TaxEndPointBuilder;  
import java.util.concurrent.CompletableFuture;  
  
class TaxWithId {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    TaxEndPointBuilder builder = TaxEndPointBuilder.createWithId(1665);  
  
    // 同期的にリクエストを送信  
    TaxEndPoint responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    System.out.println(responseSync);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<TaxEndPoint> responseAsync = builder.build().handleASync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/tax?idol_name=春日未来&music_type=joint,cg`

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
    TaxEndPoint responseSync = builder.build().handleSync();  
  
    // 取得した情報を出力  
    System.out.println(responseSync);  
  
    // 非同期的にリクエストを送信  
    CompletableFuture<TaxEndPoint> responseAsync = builder.build().handleASync();  
  
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

### /music エンドポイント

詳しい説明はこちらから

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/music?id=3525`

```java
import hajimeapi4j.api.endpoint.MusicEndPoint;  
import hajimeapi4j.internal.builder.MusicEndPointBuilder;  
import java.util.concurrent.CompletableFuture;  
  
class Scratch {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    MusicEndPointBuilder builder = MusicEndPointBuilder.createWith(3525);  
    
    // 同期的にリクエストを送信  
    MusicEndPoint responseSync = builder.build().handleSync();  
    
    // 取得した情報を出力  
    System.out.println(responseSync);  
    
    // 非同期的にリクエストを送信  
    CompletableFuture<MusicEndPoint> responseAsync = builder.build().handleASync();  
    
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/music?id=2907&hide=cd-member,live-member`

```java
import hajimeapi4j.api.endpoint.MusicEndPoint;  
import hajimeapi4j.internal.builder.MusicEndPointBuilder;  
import hajimeapi4j.util.enums.MusicParameter.Hide;  
import java.util.concurrent.CompletableFuture;  
  
class Scratch {  
  
  public static void main(String[] args) {  
    // ビルダークラスからインスタンスを生成  
    MusicEndPointBuilder builder = MusicEndPointBuilder.createWith(2907);  
    
    // パラメータを設定  
    builder.setHide(Hide.CD_MEMBER, Hide.LIVE_MEMBER); // CDメンバーとライブメンバーを非表示にする  
    
    // 同期的にリクエストを送信  
    MusicEndPoint responseSync = builder.build().handleSync();  
    
    // 取得した情報を出力  
    System.out.println(responseSync);  
    
    // 非同期的にリクエストを送信  
    CompletableFuture<MusicEndPoint> responseAsync = builder.build().handleASync();  
    
    // コールバックを設定  
    responseAsync.thenAccept(System.out::println);  
  }  
}
```

### /movie エンドポイント

詳しい説明はこちらから

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/movie?id=3474`

```java

class MovieEndPoint {

  public static void main(String... args) {
    // ビルダークラスからインスタンスを生成
    MovieEndPointBuilder builder = MovieEndPointBuilder.createWith(3474);

    // 同期的にリクエストを送信
    MusicEndPoint responseSync = builder.build().handleSync();

    // 取得した情報を出力
    responseSync.get().ifPresent(System.out::println);

    // 非同期的にリクエストを送信
    CompletableFuture<MovieEndPoint> responseAsync = builder.build().handleAsync();

    // コールバックを設定
    String response = responseAsync.thenAccept(Optional::get);
  }
}
```

API公式ドキュメント例：`https://api.fujiwarahaji.me/v3/movie?id=4436&plain=true`

```java

class MovieEndPoint {

  public static void main(String... args) {
    // ビルダークラスからインスタンスを生成
    MovieEndPointBuilder builder = MovieEndPointBuilder.createWith(3474);

    builder.setPlain(true);

    // 同期的にリクエストを送信
    MusicEndPoint responseSync = builder.build().handleSync();

    // 取得した情報を出力
    responseSync.get().ifPresent(System.out::println);

    // 非同期的にリクエストを送信
    CompletableFuture<MovieEndPoint> responseAsync = builder.build().handleAsync();

    // コールバックを設定
    String response = responseAsync.thenAccept(Optional::get);
  }
}
```

#### 使用APIについて

Copyright © デレマス・ミリマス・シャニマス楽曲DB ふじわらはじめ All Rights Reserved.

[ふじわらはじめAPI](https://api.fujiwarahaji.me/doc) は [デレマス・ミリマス・シャニマス楽曲DB ふじわらはじめ](https://fujiwarahaji.me/)
 様が提供するAPIサービスです。
 
[Creative Commons License BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) の下でのみ使用が許可されています。
 
 ![Creative Commons BY-NC](https://licensebuttons.net/l/by-nc/4.0/88x31.png)
