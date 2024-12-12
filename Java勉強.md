https://paiza.jp/works/java/new-primer

新・Java入門編8: new演算子を学習しよう

クラスをnew演算子使ってインスタンス生成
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