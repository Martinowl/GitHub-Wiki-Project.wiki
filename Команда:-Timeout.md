# Timeout
> ## Отнася се за: Windows Server 2003, Windows Vista, Windows XP, Windows Server 2008, Windows 7, Windows Server 2003 R2, Windows Server 2008 R2, Windows Server 2000, Windows Server 2012, Windows 8 Поставя на пауза командния процесор за определения брой секунди.

### Примери
1. Синтаксис

```sh
timeout/t <TimeoutInSeconds> [/nobreak]
```

2. За да поставите на пауза командния процесор за десет секунди, въведете:

```sh
timeout /t 10
```

3. За да поставите командния процесор на пауза за неопределено време, докато не бъде натиснат клавиш, въведете:

```sh
timeout /t -1
```