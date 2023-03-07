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
Invocation.Routed = True;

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
Для создания нового сообщения в 1С Предприятие из внешней системы необходимо чтобы был опубликован HTTP-сервис "FL_AppEndpoint".
Путь к сервису выглядит таким образом: `http://<ip>:<port>/<base>/hs/v1/<Exchange>/<Operation>/<Type>`, где:
* `<ip>:<port>` - адрес публикации информационной базы,
* `<base>` - имя базы данное при публикации,
* `<Exchange>` - имя обмена которое было сохранено в справочнике "**Exchanges**"
* `<Operation>` - операция которую нужно вызвать. Также задается при настройке обмена.
* `<Type>` - тип выполнения запроса. Возможны варианты: `async`, `sync`. При использовании `sync` результат выполнения будет возвращен в место вызова. Когда используется `async` сообщение будет зафиксировано без возврата результата, и выполнится в фоне при наличии свободных ресурсов фонового задания.

Пример выполнения простого запроса:
```
curl "http://<ip>:<port>/<base>/hs/v1/<Exchange>/<Operation>/<Type>" \
  -X POST \
  -d "{}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Basic VXNlcjpQYXNzd29yZA=="
```

## Route

### Scheduled routing
Для фоновой маршрутизации сообщений в каждый обмен с созданием заданий в конфигурации должны быть включены регламентные задания.
Чтобы настроить параметры фоновой маршрутизации необходимо в командном интерфейсе выбрать "Messages".
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/message-set-setting-routing-messages-0.png" alt="Картинка недоступна">
В форме списка нужно нажать на кнопку с календарем.
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/message-set-setting-routing-messages-1.png" alt="Картинка недоступна">
В открывшейся форме настроек нужно:
1. установить галочку "Use".
2. в поле "User name" установить пользователя от имени которого будут выполнятся все операции.
3. Задать расписание для фонового задания. Оптимальной является настройка: "e**very day; every 15 seconds**".
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/message-set-setting-routing-messages-2.png" alt="Картинка недоступна">

### Manual routing
Вручную можно выполнить только сообщения которые еще не были маршрутизированые.
Для этого можно нажать на кнопку `"Start job routing(immediately)"` или вызвать контекстное меню для выбранных сообщений `"Manual route"`.

<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/messages/message-manual-routing.png" alt="Картинка недоступна">

## Route and run
Если необходимо из кода маршрутизировать сообщение и выполнить задания которые будет созданны по сообщению - можно воспользоваться следующим кодом:
```
Invocation = Catalogs.FL_Messages.NewInvocation();
Invocation.EventSource = "Catalogs.Nomenclature";
Invocation.Operation = Catalogs.FL_Operations.Read;
Invocation.Routed = True;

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
В случае если каналов много или мы не знаем его названия, а канал добавлен в настройки обмена можно указать `Channel` равно `Undefined`
```
Invocation = Catalogs.FL_Messages.NewInvocation();
Invocation.EventSource = "Catalogs.Nomenclature";
Invocation.Operation = Catalogs.FL_Operations.Read;
Invocation.Routed = True;

Exchange = FL_CommonUse.ReferenceByDescription(Metadata.Catalogs.FL_Exchanges, 
          "elastic_products");

Message = Catalogs.FL_Messages.Create(Invocation);

Catalogs.FL_Messages.RouteAndRun(
      Message,
      Exchange,
      Undefined);
```