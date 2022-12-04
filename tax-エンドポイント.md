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

