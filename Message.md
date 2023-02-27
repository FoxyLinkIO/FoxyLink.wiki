Description for message object

## Register message

### Catch «1C:Enterprise» events
Для регистрации события, которое происходит внутри 1С нужно сделать следующие настройки:
1. В командном интерфейсе подсистемы FoxyLink выбрать "Messages".
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/all-command-interface.png" alt="">
2. В открывшейся форме нажимаем на кнопку "Edit publishers list"
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/add-new-publisher-1.png" alt="">
3. Откроется форма с отображением всех метаданных которые есть в нашей конфигурации. Нужно установить галочку напротив объекта и выбрать какая операция с объектом нам нужна.
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/add-new-publisher-2.png" alt="">
4. Сохраняем изменения.

### Create message from invocation structure
Из кода можно также создать сообщение которое будет обработано подсистемой.
Пример кода:
```
Invocation = Catalogs.FL_Messages.NewInvocation();
Invocation.EventSource = "Catalogs.Nomenclature";
Invocation.Operation = Catalogs.FL_Operations.Read;

Exchange = FL_CommonUse.ReferenceByDescription(Metadata.Catalogs.FL_Exchanges, 
          "elastic_products");
Channel = FL_CommonUse.ReferenceByDescription(Metadata.Catalogs.FL_Channels,
          "Elasticsearch-alps");

Message = Catalogs.FL_Messages.Create(Invocation);

Catalogs.FL_Messages.RouteAndRun(
      Message,
      Exchange,
      Channel);
```

### Create message from «1C:Enterprise» HTTP Service

## Route

### Scheduled routing

### Manual routing

## Route and run