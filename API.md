Examples shown below

```java
public class LoseCoinsPunishment extends Punishment {

	public LoseCoinsPunishment() {
		super("LOOSECOINS", 1);
	}

	public void onQuit(String label, String[] args) {
		System.out.println(getPlayer().getName() + " has lost " + args[0] + " coins :(");
	}
}
```