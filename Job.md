Description for job object

## Register Job

### Scheduled execution
Для фоновой выполнения заданий  в конфигурации должны быть включены регламентные задания.
Чтобы включить выполнение заданий необходимо:
1. В командном интерфейсе подсистемы **FoxyLink** выбрать "Jobs".
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/jobs/job-action-in-command-interface.png" alt="">
2. В форме списка заданий нажать на кнопку с календарем.
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/jobs/job-scheduling-setting-1.png" alt="">
3. В открывшейся форме настроек нужно:
* установить галочку "Use".
* в поле "User name" установить пользователя от имени которого будут выполнятся все операции.
* Задать расписание для фонового задания. Оптимальной является настройка: "every day; every 15 seconds".
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/jobs/job-scheduling-setting-2.png" alt="">

### Create job from structure
Для создания задания нужно сначала создать сообщение, и вызвать его маршрутизацию в нужный обмен:
```
Invoke = False;
Isolated = False;
Priority = 5;
AppEndpoint = Undefined;

Exchange = FL_CommonUse.ReferenceByDescription(
    Metadata.Catalogs.FL_Exchanges, 
    "Test HTTP(http.bin)");
    
Invocation = Catalogs.FL_Messages.NewInvocation();
Invocation.EventSource = "Catalog.FL_Exchanges";
Invocation.Operation = Catalogs.FL_Operations.Update;

Catalogs.FL_Messages.AddToContext(Invocation, "Ref", 
    Exchange);
    
Message = Catalogs.FL_Messages.Create(Invocation);

MessageObject = Message.GetObject();
MessageObject.Routed = True;

ExchangeAttributes = FL_CommonUse.ObjectAttributesValues(
    Exchange,
    "Events,
    |Operations,
    |Channels,
    |ChannelResources");
    
TableEvents = ExchangeAttributes.Events.Unload();
TableOperations = ExchangeAttributes.Operations.Unload();
TableChannels = ExchangeAttributes.Channels.Unload();

AppResources = ExchangeAttributes.ChannelResources.Unload();

FilterParameters = New Structure;
FilterParameters.Insert("Operation", Invocation.Operation);

FilterResultEvents = TableEvents.FindRows(FilterParameters);
FilterResultOperation = TableOperations.FindRows(FilterParameters);
FilterResultChannels = TableChannels.FindRows(FilterParameters);
FilterResultAppResources = AppResources.FindRows(FilterParameters);

JobData = FL_BackgroundJob.NewJobData();
JobData.State = Catalogs.FL_States.Enqueued;

If FilterResultEvents.Count() = 1 Then
    
    EventData = FilterResultEvents[0];
    JobData.MethodName = EventData.EventHandler;
    JobData.Transactional = EventData.Transactional;
    
EndIf;

If FilterResultOperation.Count() = 1 Then
    
    OperationData = FilterResultOperation[0];
    Invoke = OperationData.Invoke;
    Isolated = OperationData.Isolated;
    Priority = OperationData.Priority;
    
    JobData.Invoke = Invoke;
    JobData.Isolated = Isolated;
    JobData.Priority = Priority;
    
EndIf;

AppProperties = Catalogs.FL_Channels.NewAppProperties();
    AppProperties.AppEndpoint = Exchange;
    
FL_BackgroundJob.AddToJobInputData(JobData, "AppProperties", 
    AppProperties);
FL_BackgroundJob.AddToJobInputData(JobData, "Invocation", 
    Invocation);
ExchangeJob = FL_BackgroundJob.Enqueue(JobData);

NewRow = MessageObject.Exchanges.Add();
NewRow.Exchange = Exchange;
NewRow.Job = ExchangeJob;

If ValueIsFilled(FilterResultChannels) Then
    
    For Each ChannelData In FilterResultChannels Do
        
        AppProperties = Catalogs.FL_Channels.NewAppProperties();
        AppProperties.AppEndpoint = AppEndpoint;
        
        JobData = FL_BackgroundJob.NewJobData();
        JobData.Invoke = Invoke;
        JobData.Isolated = Isolated;
        JobData.MethodName = "Catalogs.FL_Channels.ProcessMessage";
        JobData.Priority = Priority;
        JobData.State = Catalogs.FL_States.Awaiting;
        
        For Each AppResource In FilterResultAppResources Do
            
            NewResource = AppProperties.AppResources.Add();
            FillPropertyValues(NewResource, AppResource);
            
        EndDo;
        
        FL_BackgroundJob.AddToJobInputData(
            JobData, "AppProperties", AppProperties);
            
        AppEndpointJob = FL_BackgroundJob.ContinueWith(ExchangeJob, JobData);
        
        NewRow = MessageObject.AppEndpoints.Add();
        NewRow.Endpoint = AppEndpoint;
        NewRow.Exchange = Exchange;
        NewRow.Job = AppEndpointJob;
        
    EndDo;
    
EndIf;

MessageObject.Write();
```

## Trigger Job

### Scheduled trigger
Если фоновые задания включены и настроено расписание выполнения заданий, то все не выполненные задания будут автоматически обработаны в порядке создания в зависимости от приоритетов.

### Manual trigger
Если на работу фоновых заданий стоит блокировка - можно вручную запустить задания.
Для этого в форме списка заданий нужно вызвать контексное меню по виделенным заданиям и выбрать "Trigger selected". 
<img src="https://raw.githubusercontent.com/FoxyLinkIO/FoxyLink/develop/img/jobs/job-manual-execution.png" alt="">

### Programm trigger
Для немедленого выполнения задания из кода вызываем метод **"RouteAndRun"**.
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

### Direct Channel
Если нужно выполнить задание без его регистрации в справочнике заданий во избежание повторений в случае неудачи когда будет отсутствовать слушатель можно сразу отправить данные на выполнение в канал:
Способ 1(упрощенный):
```
Login = "login";
Password = "password";

CompositionInvocation = Catalogs.FL_Messages.NewInvocation();
CompositionInvocation.Operation = Catalogs.FL_Operations.Send;

Catalogs.FL_Messages.AddToContext(CompositionInvocation, "login", 
	Login);
Catalogs.FL_Messages.AddToContext(CompositionInvocation, "password", 
	Password);

Exchange = FL_CommonUse.ReferenceByDescription(
    Metadata.Catalogs.FL_Exchanges, "exchange_name");

// Get result from Data composition schema.
ResultComposition = Catalogs.FL_Messages.RouteAndRunOutputResult(
	CompositionInvocation, Exchange);
		
SendInvocation = Catalogs.FL_Jobs.GetFromJobResult(
	ResultComposition, "Invocation");
	
AppProperties = Catalogs.FL_Channels.NewAppProperties();
    
FL_EncryptionClientServer.AddFieldValue(
	AppProperties.AppResources,
	"HTTPMethod",
	"POST");

FL_EncryptionClientServer.AddFieldValue(
	AppProperties.AppResources,
	"/api/v1/product",
	"POST");

AppEndpoint = FL_CommonUse.ReferenceByDescription(
	Metadata.Catalogs.FL_Channels, "Channel_name");
AppProperties.AppEndpoint = AppEndpoint;

JobResult = Catalogs.FL_Channels.ProcessMessage(AppProperties, 
	SendInvocation);

ReadSettings = New Structure;
ReadSettings.Insert("ReadToMap", False);

OutInvocation = Catalogs.FL_Jobs.GetFromJobResult(
	JobResult, "Invocation");
	
APIResponse = Catalogs.FL_Messages.ReadInvocationPayload(
	OutInvocation, ReadSettings);
```

Способ 2(с дополнительными настройками):
```
Login = "login";
Password = "password";

CompositionInvocation = Catalogs.FL_Messages.NewInvocation();
CompositionInvocation.Operation = Catalogs.FL_Operations.Send;

Catalogs.FL_Messages.AddToContext(CompositionInvocation, "login", 
	Login);
Catalogs.FL_Messages.AddToContext(CompositionInvocation, "password", 
	Password);

Exchange = FL_CommonUse.ReferenceByDescription(
    Metadata.Catalogs.FL_Exchanges, "exchange_name");

// Get result from Data composition schema.
ResultComposition = Catalogs.FL_Messages.RouteAndRunOutputResult(
	CompositionInvocation, Exchange);
		
SendInvocation = Catalogs.FL_Jobs.GetFromJobResult(
	ResultComposition, "Invocation");
	
AppProperties = Catalogs.FL_Channels.NewAppProperties();
    
FL_EncryptionClientServer.AddFieldValue(
	AppProperties.AppResources,
	"HTTPMethod",
	"POST");

FL_EncryptionClientServer.AddFieldValue(
	AppProperties.AppResources,
	"/api/v1/product",
	"POST");

JobResult = Catalogs.FL_Jobs.NewJobResult();

AppEndpoint = FL_CommonUse.ReferenceByDescription(
	Metadata.Catalogs.FL_Channels, "Channel_name");
	
ChannelFields = FL_CommonUse.ObjectAttributesValues(
	AppEndpoint,
	"BasicChannelGuid,
	|Connected,
	|Log,
	|ChannelData,
	|EncryptedData");

If NOT ChannelFields.Connected Then
       
	JobResult.LogAttribute = NStr("
		|en='The endpoint is not connected to the application.';
		|ru='Конечная точка не подключена к приложению.';
		|uk='Кінцева точка не підключена до додатку.';
		|en_CA='The endpoint is not connected to the application.'");
	JobResult.StatusCode = FL_InteriorUseCached
		.InternalServerErrorStatusCode();
	JobResult.Success = FL_InteriorUseCached.IsSuccessHTTPStatusCode(
		JobResult.StatusCode);
	Return JobResult;
	
EndIf;

Try
    
	AppEndpointProcessor = FL_InteriorUse.NewAppEndpointProcessor(
		ChannelFields.BasicChannelGuid);
			
	// Shows wether log is to be turned on.
	If ChannelFields.Log Then
		JobResult.LogAttribute = "";        
	EndIf;
	
	ChannelData = ChannelFields.ChannelData.Unload();
	EncryptedData = ChannelFields.EncryptedData.Unload(); 
	
	AppEndpointProcessor.ChannelData.Load(ChannelData);
	AppEndpointProcessor.ChannelResources.Load(AppProperties.AppResources);
	AppEndpointProcessor.EncryptedData.Load(EncryptedData);
				
	AppEndpointProcessor.DeliverMessage(Invocation, JobResult);      
		
Except
	
	ErrorInformation = ErrorInfo();
	FL_InteriorUse.WriteLog("FoxyLink.Integration.DeliverMessage", 
		EventLogLevel.Error,
		Metadata.Catalogs.FL_Channels,
		ErrorInformation, 
		JobResult);

EndTry;

JobResult.Success = FL_InteriorUseCached.IsSuccessHTTPStatusCode(
	JobResult.StatusCode);
Return JobResult;
```