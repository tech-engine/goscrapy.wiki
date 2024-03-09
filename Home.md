# GoScrapy: Wiki

<p align="center">
  <img width="800" src="https://github.com/tech-engine/goscrapy/blob/main/logo.webp">
</p>

## Goscrapy cli.
Goscrapy provides the **goscrapy cli** tool to help you **scaffold a goscrapy project**.

**Usage**

* **Install**

```sh
go install github.com/tech-engine/goscrapy@latest
```

* **Verify installation**

```sh
goscrapy -v
```


* **Create a project**

```sh
goscrapy startproject scrapejsp
```

* **Create a custom pipeline**

```sh
goscrapy pipeline export_2_DB
```

## Base Concepts

**GoScrapy** operates around the below three concepts.

- **[Job](#job):** Describes an input to your spider.
- **[Record](#record):** Represents an output produced by your spider.
- **[Spider](#spider):** Contains the main logic of your scraper.


### Job
Job **represents an input** to goscrapy spider and must implement **core.IJob** interface.

```go
type IJob interface {
    Id() string
}
```

**[job.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/scrapejsp/job.go)**
```go
type Job struct {
    id string
    // add your own fields here
}

func (j *Job) Id() string {
    return j.id
}
```

### Record
A Record **represents an output** produced by a spider(via yield) and must implement **core.IOutput**.

```go
type IOutput interface {
    Record() *Record
    RecordKeys() []string
    RecordFlat() []any
    Job() IJob
}
```

**[record.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/scrapejsp/record.go)**
```go
type Record struct {
    J    *Job   `json:"-" csv:"-"`
}

func (r *Record) Record() *Record {
    return r
}

func (r *Record) RecordKeys() []string {
    ....
    keys := make([]string, numFields)
    ....
    return keys
}

func (r *Record) RecordFlat() []any {
    ....
    return slice
}

func (r *Record) Job() core.IJob {
    return r.J
}
```

### Spider
Encapsulates the main logic of a goscrapy spider. We embed **gos.ICoreSpider** to make our spider work.

**[spider.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/scrapejsp/spider.go)**
```go
type Spider struct {
    gos.ICoreSpider[*Record]
}

func NewSpider(core gos.ICoreSpider[*Record]) *Spider {
    return &Spider{
        core,
    }
}

// This is the entrypoint to the spider
func (s *Spider) StartRequest(ctx context.Context, job *Job) {
    // for each request we must call NewRequest() and never reuse it
    req := s.NewRequest()

    var headers http.Header

    /* GET is the request method, method chaining possible
    req.Url("<URL_HERE>").
    Meta("MY_KEY1", "MY_VALUE").
    Meta("MY_KEY2", true).
    Header(headers)
    */
    
    /* POST
    req.Url(<URL_HERE>)
    req.Method("POST")
    req.Body(<BODY_HERE>)
    */
    
    // call the next parse method
    s.Request(req, s.parse)
}

// can be called when spider exits
func (s *Spider) Close(ctx context.Context) {
}

func (s *Spider) parse(ctx context.Context, resp core.IResponseReader) {
    // response.Body()
    // response.StatusCode()
    // response.Header()
    // response.Bytes()
    // response.Meta("MY_KEY1")
	
    // yielding output pushes output to be processed by pipelines, also check output.go for the fields
    var data Record

    err := json.Unmarshal(resp.Bytes(), &data)
    if err != nil {
	log.Panicln(err)
    }

    // s.Yield(&data)
}
```

## Settings
In addition to all the files discussed, we also have **settings.go** where we can import all middlewares and pipelines we want to use in our project.

**[settings.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/scrapejsp/settings.go)**
```go
...
// Middlewares here
var MIDDLEWARES = []middlewaremanager.Middleware{
	middlewares.Retry(),
	middlewares.MultiCookieJar,
	middlewares.DupeFilter,
}

var export2CSV = pipelines.Export2CSV[*Record](pipelines.Export2CSVOpts{
	Filename: "itstimeitsnowornever.csv",
})

// Pipelines here
var PIPELINES = []pm.IPipeline[*Record]{
	export2CSV,
	// export2Json,
}
...
```
in **[main.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/main.go)** we can use like below

```go
...
    gos := gos.New[*scrapejsp.Record]()

    // use middlewares
    gos.MiddlewareManager.Add(scrapejsp.MIDDLEWARES...)

    // use pipelines
    gos.PipelineManager.Add(scrapejsp.PIPELINES...)
...
```


## Examples
* [scrapejsp](https://github.com/tech-engine/goscrapy/tree/main/_examples/scrapejsp)

More examples coming...

## Usage

**[main.go](https://github.com/tech-engine/goscrapy/blob/main/_examples/scrapejsp/main.go)**.

```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())

    var wg sync.WaitGroup
    wg.Add(1)

    // create a new gos(goscrapy) - uses the default in built http client
    gos := gos.New[*scrapejsp.Record]()

    // need to start it a separate go routine
    go func() {
	defer wg.Done()

        // blocking
	err := gos.Start(ctx)

	if err != nil && errors.Is(err, context.Canceled) {
	    return
	}

	fmt.Printf("failed: %q", err)
    }()

    // bind our spider with goscrapy
    spider := scrapejsp.NewSpider(gos)

    // start the scraper with a job, currently nil is passed but you can pass your job here
    spider.StartRequest(ctx, nil)

    OnTerminate(func() {
	fmt.Println("exit signal received: shutting down gracefully")
	cancel()
        // spider.Close(ctx) we can call our spider's Close function here
	wg.Wait()
    })
}
```

## Customize the [Default](https://github.com/tech-engine/goscrapy/blob/main/cmd/gos/client.go#L135) client.

Option                 |Description                                                                         |Default                                     
-----------------------|------------------------------------------------------------------------------------|--------------------------------------------
WithProxies            |Accepts multiple proxy url strings.                                                 |by default client uses proxy from enviroment
WithTimeout            |Http client timeout.                                                                |10 seconds                                  
WithMaxIdleConns       |Controls the max no. of idle(keep-alive) conns. across all hosts. 0 means unlimited.|100                                         
WithMaxIdleConnsPerHost|Same as WithMaxIdleConns but per host.                                              |100                                         
WithMaxConnsPerHost    |Limits the total no. of conns. per host. 0 mean unlimited.                          |100                                         
WithProxyFn            |Accepts a custom proxy function for transport.                                      |Round robin                                 

```go
func main () {
    // default client options
    // proxies := gos.WithProxies("proxy_url1", "proxy_url2", ...)
     
    // gos := gos.New[*scrapejsp.Record]().WithClient(
    // 	  gos.DefaultClient(proxies),
    // )

    // we can also provide in our custom client
    // gos := gos.New[*scrapejsp.Record]().WithClient(myCustomHTTPClient)
}
```

## Settings


## Pipelines 
Pipelines help in **managing**, **transforming**, and **fine-tuning** the scraped data.

### Built-in Pipelines

- **[Export2CSV](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/pipelines/export_to_csv.go)**
- **[Export2JSON](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/pipelines/export_to_json.go)**
- **[Export2GSHEET](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/pipelines/export_to_gsheet.go)**
- **[Export2MONGODB](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/pipelines/export_to_mongodb.go)**
- **[Export2FIREBASE](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/pipelines/export_to_firebase.go)**

### Use Pipelines
We can add pipelines using **coreSpider.PipelineManager.Add()**.

```go
func main() {
    ....
    // use export 2 csv pipeline
    export2Csv := pipelines.Export2CSV[*scrapejsp.Record](pipelines.Export2CSVOpts{
	Filename: "itstimeitsnowornever.csv",
    })

    // use export 2 json pipeline
    export2Json := pipelines.Export2JSON[*scrapejsp.Record](pipelines.Export2JSONOpts{
	Filename:  "itstimeitsnowornever.json",
	Immediate: true,
    })

    // we can use piplines
    gos.PipelineManager.Add(
        export2Csv,
        export2Json,
    )
    ....
}
```

### Pipeline Group
A **Group** allows us to **execute multiple pipelines concurrently. All pipelines in a group behave as one single pipeline**. This can be useful in scenarios we may want to export our data both to multiple destinations. Instead of exporting sequentially, we can bundle them together in a group.

**Pipelines in a group shouldn't be used for data transformation** but for independent tasks like data exporting to a database etc.

```go
func main() {
    ....

    // create a group
    pipelineGroup := pipelinemanager.NewGroup[*Record]()

    // add pipelines to group
    pipelineGroup.Add(export2Csv, export2Json)

    // use group as if it were a single pipeline
    gos.PipelineManager.Add(pipelineGroup)
    ....
}
```

## Middlewares
**GoScrapy** also support inbuilt and custom middlewares for manipulation outgoing request.

### Built-in Middlewares
- **[MultiCookieJar](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/middlewares/multi_cookiejar.go)** 	- used for maintaining different cookie sessions while scraping.
- **[DupeFilter](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/middlewares/dupefilter.go)** 	- filters duplicate requests
- **[Retry](https://github.com/tech-engine/goscrapy/blob/main/pkg/builtin/middlewares/retry.go)** - retry request with exponential back-off upon failure or with http status codes **500, 502, 503, 504, 522, 524, 408, 429**

Option        |Description                                                                              |Default                               
--------------|-----------------------------------------------------------------------------------------|--------------------------------------
MaxRetries    |Additional retries after failure.                                                        |3                                     
Codes         |Http code to trigger retry.                                                              |500, 502, 503, 504, 522, 524, 408, 429
BaseDelay     |Exponential Backoff multiplier.                                                          |1 second                              
Cb            |Callback executed after every retry. If callback returns false, further retry is skipped.|nil                                                       


### Use Middlewares
We can add middlewares using **gos.MiddlewareManager.Add()**.

```go
func main () {
    ....
    // goScrapy instance
    gos.MiddlewareManager.Add(
	middlewares.DupeFilter,
	middlewares.MultiCookieJar,
        middlewares.Retry() // you can pass in retry options table
    )
    ....
}
```

## Custom Pipelines
**GoScrapy** supports custom pipelines. To create one, you can use **goscrapy cli**.

```sh
abc\go\go-test-scrapy>scrapejsp> goscrapy pipeline export_2_DB

✔️  pipelines\export_2_DB.go

✨ Congrates, export_2_DB created successfully.
```

## Custom middlewares
To create one, you can use **goscrapy cli**. Custom middlewares must have the below function signature.

```go
func MultiCookieJar(next http.RoundTripper) http.RoundTripper {
	return core.MiddlewareFunc(func(req *http.Request) (*http.Response, error) {
		// you middleware custom code here
	})
}
```

## Contact
[Discord](https://discord.gg/FPvxETjYPH)
