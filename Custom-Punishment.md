# How to create a Custom Punishment

## Create a Custom Punishment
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

If you don't want any arguments then only specify the name in the constructor

```java
public class LoseCoinsPunishment extends Punishment {

	public LoseCoinsPunishment() {
		super("LOSECOINS");
	}

	public void onQuit(String label, String[] args) {
		System.out.println(getPlayer().getName() + " has lost 10000 coins :(");
	}
}
```
Punishment extends Listener so if you want to add an event here you can

## Registering the punishment

You need to register your punishment by doing

```java
PunishmentManager.registerPunishment(new LoseCoinsPunishment());
```

by default that method does not register events, but to do so you can specify your `JavaPlugin`

```java
PunishmentManager.registerPunishment(new LoseCoinsPunishment(), this);
```

## Config

Your punishment should be added like this in the config

```yml
punishment:
  - "LOSECOINS:10000"
```

If you have no arguments then just remove `:` and all the stuff past that

```yml
punishment:
  - "LOSECOINS"
```

## Congratulations

You have created a custom punishment!

Both of the punishments showed should print `Player has lost 10000 coins :(`