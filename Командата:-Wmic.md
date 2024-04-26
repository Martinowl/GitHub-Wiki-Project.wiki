# Wmic
> ## Описание: Отнася се за: Windows Vista, Windows Server 2008, Windows 7, Windows Server 2008 R2, Windows Server 2012, Windows 8 Показва WMI информация в интерактивна командна обвивка.

### Примери
1. За да покажете текущите стойности на всички глобални превключватели, въведете:

```sh
wmic context
```

2. Изход, подобен на следните дисплеи:

```sh
NAMESPACE    : root\cimv2
ROLE         : root\cli
NODE(S)      : BOBENTERPRISE
IMPLEVEL     : IMPERSONATE
[AUTHORITY   : N/A]
AUTHLEVEL    : PKTPRIVACY
LOCALE       : ms_409
PRIVILEGES   : ENABLE
TRACE        : OFF
RECORD       : N/A
INTERACTIVE  : OFF
FAILFAST     : OFF
OUTPUT       : STDOUT
APPEND       : STDOUT
USER         : N/A
AGGREGATE    : ON
```

3. За да промените идентификатора на езика, използван от командния ред, на английски (локален идентификатор 409), въведете:

```sh
wmic /locale:ms_409
```