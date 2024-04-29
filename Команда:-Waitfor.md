#  Waitfor
> ## Отнася се за: Windows Server 2003, Windows Vista, Windows XP, Windows Server 2008, Windows 7, Windows Server 2003 с SP2, Windows Server 2003 R2, Windows Server 2008 R2, Windows Server 2000, Windows Server 2012, Windows Server 2003 с SP1, Windows 8 Изпраща или чака сигнал на система. Waitfor се използва за синхронизиране на компютри в мрежа.

### Примери
1. За да изчакате получаването на сигнала "espresso\build007", въведете:
```sh
waitfor espresso\build007
```

2. За да изчакате 10 секунди за получаване на сигнала "espresso\compile007", преди да изтече времето за изчакване, въведете:

```sh
waitfor /t 10 espresso\build007
```

3.За да активирате ръчно сигнала "espresso\build007", въведете:

```sh
waitfor /si espresso\build007
```