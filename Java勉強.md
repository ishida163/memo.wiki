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

public class Main {
import java.util.ArrayList;

public class Main {
    public static void main(String... args) {
        ArrayList<String> members = new ArrayList<>(); //右側の<>内のジェネリクス(型)は省略可能
        members.add("kirishima");
        System.out.println(members);
    }
}
}
```