### Examples shown below

Creating a basic punishment
-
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
Punishment extends Listener so if you want to add an event here you can

To register your custom punishment
-
```java
PunishmentManager.registerPunishment(new LoseCoinsPunishment());
```

by default the class does not register the Listener but to do so you can specify plugin
```java
PunishmentManager.registerPunishment(new LoseCoinsPunishment(), this);
```