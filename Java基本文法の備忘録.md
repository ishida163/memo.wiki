https://paiza.jp/works/java/new-primer

### 新・Java入門編8: new演算子を学習しよう

クラスからnew演算子使ってインスタンス生成
```java
public class Main {
    public static void main(String... args) {
        Item sword = new Item();

    }
}

class Item {
    public Item(){
        System.out.println("インスタンスを生成しました");
    }
}
```

### 新・Java入門編9: ArrayListを学習しよう

https://paiza.jp/works/java/new-primer/java-new-primer-9

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String... args) {
        ArrayList<String> members = new ArrayList<>();　//右辺の<>内のジェネリクスは追加可
        members.add("kirishima");
        members.add("midorikawa");

        members.add(0,"rokumura"); //順番指定して追加　出力結果:[rokumura,kirishima,midorikawa]
        members.set(2,"sato"); //要素を指定して書き換え 出力結果:[kirishima, midorikawa, nara]

        System.out.println(members.get(1)); //要素を取得 出力結果：midorikawa
        System.out.println(members);　//出力結果:[kirishima, midorikawa, rokumura]
        System.out.println(members.size()); //リストの要素数 出力結果:3

　　　　 System.out.println(members.indexOf("rokumura")); //値が合致するインデックス番号を返す,　出力結果:2
　　　 　//「.indexOf」は存在しない場合は-1を返す、値が重複する場合は、先に一致値した方のインデックス番号が変える

        System.out.println(members.contains("rokumura")); //「.contains」値がリストに存在するか　出力:true

        members.remove(0); //要素削除「.remove」で削除すると要素数減り、先頭詰めになる
        members.clear(); //全要素削除
　　　　　
　　　　　Collections.sort(members);  //昇順で並べ替える場合
　　　　　Collections.sort(members, Collections.reverseOrder()); //降順で並べ替える場合
　　　　　// import java.util.Collections; を書き忘れないように注意;

        ArrayList<String> members_copy = new ArrayList<>(members); //リストのコピー
        members.add("nara");　//コピー先リストに要素追加、コピー元には影響なし

    }
}
```

### 新・Java入門編10: forEachメソッドを学習しよう
https://paiza.jp/works/java/new-primer/java-new-primer-10


```
【forEach基本形】
コレクション変数.forEach((データ型 引数)) -> {
 System.out.println(引数);
});
```
```
【forEach略記】ラムダ式(無名関数)の場合は「データ型」や「括弧」省略が可能
コレクション変数.forEach(x -> {
  System.out.println(x);
});

コレクション変数.forEach(x -> System.out.println(x)); // 処理1行の時はこのように書ける
```

```java
import java.util.ArrayList;

public class Main {
    public static void main(String... args) {
        ArrayList<String> users = new ArrayList<>();

        users.add("kirishima");
        users.add("rokumura");
        users.add("midorikawa");

        //書き方その1
        users.forEach(user -> {
            String userUpper = user.toUpperCase(); //大文字に変換
            System.out.println(userUpper);
            }
        );

        //書き方その2
        users.forEach(user -> System.out.println(user));        
    }
}
```

### 新・Java入門編11: 拡張for文を学習しよう
https://paiza.jp/works/java/new-primer/java-new-primer-11

```java
import java.util.ArrayList;

public class Main {
    public static void main(String... args) {
        ArrayList<String> users = new ArrayList<>();
        users.add("kirishima");
        users.add("rokumura");
        users.add("midorikawa");
        
        // 拡張for文 (型 引数 : コレクション変数){
        for (String user : users) {
            System.out.println(user);
        }
    }
}

```

### 新・Java入門編12: 条件分岐を理解しよう
https://paiza.jp/works/java/new-primer/java-new-primer-12

eles文/elseif文
```java
public class Main {
    public static void main(String... args) {
        Integer i = 2;

        if (i == 1) {
            System.out.println("1位です");
        } else if (i == 2) {
            System.out.println("2位です");
        } else {
            System.out.println("最下位です");
        }
    }
```
文字列は`equals`で比較`x.equals("aaa")`
`||`または...`&&`アンド


### 新・Java入門編13: for文を学習しよう
https://paiza.jp/works/java/new-primer/java-new-primer-13

```java
        for (Integer i = 0; i < 11; i++) {
            System.out.println(i);
        }
```

```java
        ArrayList<String> users = new ArrayList<>();
        users.add("kirishima");
        users.add("rokumura");
        users.add("midorikawa");

        users.forEach(user -> System.out.println(user));
```
