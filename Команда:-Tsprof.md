# Tsprof
> ## Отнася се за: Windows Server 2008, Windows Server 2008 R2, Windows Server 2012, Windows 8 Копира информацията за потребителската конфигурация на услугите за отдалечен работен плот от един потребител на друг. 
### Примери
1. За да копирате информация за потребителска конфигурация от LocalUser1 в LocalUser2, въведете:

```sh
tsprof /update {/domain:<DomainName> | /local} /profile:<Path> <UserName>
tsprof /copy {/domain:<DomainName> | /local} [/profile:<Path>] <Src_usr> <Dest_usr>
tsprof /q {/domain:<DomainName> | /local} <UserName>
```

2. Ако искате да получите номера на версията на операционната система чрез Windows PowerShell, въведете:

```sh
$PSVersionTable.BuildVersion
```

3. Ако искате да получите номера на версията на операционната система чрез PowerShell 7.xx, въведете:

```sh
$PSVersionTable.OS
```