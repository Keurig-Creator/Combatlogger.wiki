Examples shown below

Creating a basic punishment
```java
public class LoseCoinsPunishment extends Punishment {

	public LoseCoinsPunishment() {
		super("LOSECOINS", 1);
	}

	public void onQuit(String label, String[] args) {
		System.out.println(getPlayer().getName() + " has lost " + args[0] + " coins :(");
	}
}
```