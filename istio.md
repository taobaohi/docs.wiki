大家好， 我是华尔街见闻sre团队运维工程师-张安伟， 今天和大家分享下见闻生产istio的一些实践经验，希望能对大家有帮助。
1. 切ISTIO动因
见闻后端开发团队仍然以 Golang 为主，不同业务线的技术选型不尽相同，同时存在 Python，Java 服务，这就需要 SRE 提供更易接入的微服务基础组件，常见的方案就是为每种语言提供适配的微服务基础组件，但痛点是基础组件更新维护的成本较高。
为了解决痛点，我们将目光放到服务网格，它能利用基础设施下沉来解决多语言基础库依赖的问题，不同的语言不需要再引入各种不同的服务发现、监控等依赖库，只需简单的配置并运行在给定的环境下，就能享有服务发现、流量监控、链路追踪等功能，同时网络作为最重要的通信组件，可以基于它实现很多复杂的功能，譬如智能路由、服务熔断降级等。
  2. 监控
Istio通过mixer来搜集上报的遥测数据， 并自带Prometheus、Grafana等监控组件, 可方便的对服务状态进行监控。见闻目前监控在用istio自带的, 利用Preomeheus 拉取集群指标, 经由Grafana看板展示，可直观展示出各种全局指标及应用服务指标， 包括全局QPS、全局调用成功率、各服务延时分布情况、QPS及状态码分布等(如下图所示)， 基本满足监控所需。存储暂未做持久化操作, 采用Promethus的默认的内存存储, 数据的存储策略可通过设定 Prometheus的启动参数`--storage.tsdb.retention`来设定, 见闻生产时间设定为了6h。Prometheus 服务由于数据存储原因会消耗大量内存, 所以在部署时建议将Prometheus 部署在专有的大内存node节点上, 这样如果内存使用过大导致该node节点报错 也不会对别的服务造成影响. Istio mixer担负着全网的遥测数据搜集任务，容易成为性能瓶颈， 建议和Prometheus一样将其部署在专有节点上， 避免出现问题时对应用服务造成影响。

3. 链路追踪
envoy原生支持分布式链路追踪， 如jaeger、zipkin等，见闻生产选择了Istio自带的jaeger作为自身链路追踪系统。 默认 jaeger服务为all_in_one形式, 包含jaeger-collect、 jaeger-query、jaeger-agent等组件，数据存储在内存中。见闻测试集群采用了此种部署形式。见闻生产环境基于性能与数据持久性考虑，基于cassandra存储搭建了单独的jaeger-collect、jaeger-query服务。jaeger兼容zipkin, 可以通过设定istio configmap中的`zipkinAddress`参数值为jaeger-collector对应地址, 来设置proxy的trace上报地址.  同时通过设置istio-pilot 环境变量`PILOT_TRACE_SAMPLING`来设置tracing的采样率, 见闻生产采用了1%的采样率.
tracing不像istio监控系统一样对业务代码完全无侵入性。envoy 在收发请求时若发现该请求没有相关trace headers, 就会为该请求自动创建。tracing的实现需要对业务代码稍作变动，这个变动主要用来传递trace相关的header，以便将一次调用产生的各个span串联起来。见闻底层采用 grpc 微服务框架，在Gateway层面将trace header 加入到入口grpc调用的context中，从而将trace headers 逐级传递下去(如下图)。

4. 容器就绪探活
Istio通过向Pod注入Sidecar接管流量的形式实现服务治理， 那么就会有Sidecar与业务容器状态不同步的可能， 从而造成各种的调用问题（如下图）。
① Sidecar就绪时间晚于业务容器：业务容器此时若发起调用，由于Sidecar还未就绪， 就会出现类似 no healthy upstream之类错误。若此时该Pod接收请求，就又会出现类似  upstream connect error 错误。
② Sidecar就绪时间早于业务容器：例如某业务容器初始化时间过长导致k8s误以为该容器已就绪， Sidecar开始进行处理请求， 此时就会出现类似 upstream connect error 错误。
探活涉及Sidecar、业务容器两部分，只有两部分同时就绪， 此Pod才可以正式对外提供服务。
① Sidecar探活： v1.0.3及以上版本针对Pilot-agent 新增了一个探活接口 healthz/ready，涉及 statusPort、applicationPorts、adminPort等三个端口。其基本逻辑为在statusPort上启动健康监测服务， 监听applicationPorts设定的端口是否至少有一个成功监听， 之后通过调用本地adminPort端口获取xDS同步状态。 若满足至少一个applicationPort成功监听， 且CDS、LDS都进行过同步， 则该Sidecar才被标记为Ready (如下图1)。 
② 业务容器探活： 见闻通过基本库，在所有Golang grpc后端服务中注册了一个用于健康检查的handler， 该handler可由开发人员根据自身业务自定义，最后根据handler返回值来判断业务容器状态(如下图2)。

5. 灰度部署
见闻老版后台通过直调腾讯云容器Api的方式来实现了服务更新。为了实现灰度部署（如下小视频），见闻基于Kubernetes Dashboard进行了二次开发，增加了对Istio相关资源的支持，利用Gateway、VirtualService、DestinationRule等crd实现了应用程序的灰度部署。步骤为： 
① 基于老版Deployment，用待发布镜像构建新版。
② 创建新版对应的DestinationRule，待新版Ready之后，通过VirtualService将流量路由至新版。
③ 新版没问题则下掉版，若出现问题则快速回退至老版，完成灰度部署。
为了方便开发人员服务部署，开发了精简版后台, 并对可修改部分进行了限定。最终，SRE提供两个后台，对Istio Dashboard 进行精细控制（如下小视频）。

6. 运维经验。
 **配置细节方面**:   
 ① 在配置Service时，portName需要满足<protocol>[-<suffix>]格式， 比如http2、http2-foo等。若不满足此命名规则， 该端口的流量会被默认当做TCP流量进行处理，从而会引起Proxy的异常，以及监控服务无法捕捉该协议的统计指标。  
 ② 部署时建议每个Deployment都添加上app、version两个label。一是方便进行灰度部署，而是Istio在设置分布式追踪、指标搜集时会用到这个两个label。  
 ③ 区别于纯k8s部署服务，Istio方式部署设计到诸多配置细节，才能实现功能全覆盖。建议服务配置自动化，将常用操作做到运维后台，避免手动操作描述文件。 
**API Server强依赖**：  
  ① Istio对K8s API有很强的依赖性，诸如流量控制、集群监控等。若API Server故障，则会直接导致新建服务的动态配置无法加载。  
  ②建议尽量将与API Server直接通信的服务处于随时关闭的环境。见闻曾遇到istio-policy 组件疯狂请求API Server， 导致其不可用，之后见闻在生产暂时关闭了Isito-Policy。  
**性能问题**：   
  ① Pilot Discovery组件1.0.0版本有很大性能问题，CPU占用过高。升至1.0.6版后，观察到CPU降至1.0.0版1/10。  
  ② Istio社区很活跃，需要时刻注意Istio最新版本，查看新版各个组件的性能优化及bug修复情况，将Istio当做高度模块化的系统，单独升级某些组件。

## QA
Q1：加sidecar之后优雅关闭问题。
A：没太理解你的点。优雅关闭指的是优雅销毁某Pod吗？ 销毁时Pilot会监听到该变动，下发新的配置到给sidecar中， 已保证各sidecar配置的有效性。
Q1 补充：补充一下问题，我现在遇到的问题是，pod上同时部署了sidecar和业务container，当pod被删除时，sidecar和业务container同时被干掉，业务container里有一些优雅关闭的注销，比如说注销consul，此时请求已经打不出去了。就是这个优雅关闭，不知道描述的清楚不。
Q2：学这个什么用？
A：service mesh是最近比较火的一个概念，和微服务，kubernetes有密切关系。出于以后业务发展需要，可以学习下， 增加知识储备。见闻上istio的主要目的在文章已说明，主要是基础服务的下沉，解决了语言兼容性问题， 还有一个就是灰度发布。
Q3：链路追踪的采集方式是怎样的，比如nodejs,c++等多语言如何支持的？
A：envoy本身支持链路追踪，也就是将envoy会在请求head中增加链路追踪相关的数据头，比如x-b3-traceid, x-b3-spanid等等。业务要做的就是将这些head沿着调用链路传递下去即可。所以多语言的话需要在自己的业务侧实现该逻辑。所以istio的链路追踪对业务代码还是有很小的侵入性的(这个分享中有说明)。
Q4：Istio与Spring Cloud两者的优缺点与今后的发展趋势会是怎么样？
A：见闻技术栈是Golang，所以没太认真对比过两者。从社区活跃度上将，istio > spring cloud. 稳定性方面，Spring cloud是更有优势，更适合java沉淀较深的企业。但个人感觉对于更多企业来讲，跨越了语言兼容性的istio未来发展很值得期待。
Q5：docker镜像部署可以做到代码保护吗，比如像nodejs这种非二进制执行程序的项目？
A：代码保护可以通过将镜像上传至指定云服务商上的镜像仓库中，见闻是将自己的业务镜像提交保存在了腾讯云。如果镜像泄露，那么非二进制执行程序的代码还是有泄露风险的。
Q6：选型时为什么没考虑linkerd？
A：选型之初也调研了linkerd， 对比下来，istio拥有更多活跃的开源贡献者，迭代速度快，以及istio架构相较于见闻有较大可行性，所以选择了istio作为实践方案。
Q7：Istio在做运维部署时没有UI工具，你们如何实现运维人员更加便捷地使用？
A：见闻基于k8官方的dashboard， 对内容进行了扩充，增加了对gateway，virtualservice等istio crd资源的支持， 同时增加了灰度部署等和见闻运维业务相关的功能，所以一定程度上解决了运维部署的问题。
Q8：istio dashbord视频中的ui界面与k8s整合在一起了吗？是独立部署的web应用服务？基于go实现？
A：是的， Golang。 基于k8s官方dashboard增加了对istio的支持。
Q9：流量从sidecar 代理势必会对请求响应时间有影响，这个有没有更详细案例的说明性能上的损耗情况？
A：sidecar的转发其实带来了性能一定的性能损耗。4核8G服务器，上面运行Proxy服务和API服务，API服务只返回ok字样。(此测试只测试极限QPS) 单独测试API服务的QPS在59k+，平均延时在1.68ms，CPU占用4核。 通过代理访问的QPS6.8k+，平均延时14.97ms，代理CPU占用2核，API服务CPU占用2核。 CPU消耗以及转发消耗降低了QPS，增加了延时，通过增加机器核数并增加服务部署数量缓解该问题，经过测试环境测试，延时可以接受。
Q10：sidecar在生产中资源占用为多少？是否会对集群资源占用很多
A：已单个Pod为例， 见闻业务单个Pod中sidecar所占资源约占整个Pod所耗资源的1/10
Q13：jeager你们是进行了代码埋点吗？更为底层代码级别的追踪，有用其他方案吗？
A: envoy本身对tracing有良好的支持，所以业务端所做的改动只需将其所产生的追踪数据延续下去即可。上istio之前，见闻在相关微服务中通过在基础库中增加链路追踪逻辑（zipkin）实现了链路追踪， 不过只做了Golang版，多语言兼容开发运维难度较大。
Q14：mixer在生产中的qps能达到多少，能否满足性能要求
A：生产qps 在5k左右， 满足见闻业务需求
Q15：相信咱们的mixer在生产环境中，也出现过瓶颈，咱们从哪几个大方向优化的？如何优化的？方面讲解一下吗？
A：mixer见闻在生产过程中所遇的吭在于policy组件， 会疯狂的list pod，导致api server 负载骤增，之后见闻基于自身业务关闭了Policy。
Q16 : 补充一下问题，我现在遇到的问题是，pod上同时部署了sidecar和业务container，当pod被删除时，sidecar和业务container同时被干掉，业务container里有一些优雅关闭的注销，比如说注销consul，此时请求已经打不出去了。就是这个优雅关闭，不知道描述的清楚不。
另外还有一个生命周期问题，就是启动时候，在业务container启动过程中有一个请求需要访问k8s service，此时proxy还没有拉取cluster等配置没有完成，proxy未启动完成。此时的请求是访问不出去的，可以用探活解决吗。目前我是加了超时机制，但是感觉不妥。
A: 见闻之前基于etcd在做服务发现，也遇到过类似服务注销不掉问题，增加相关超时过期机制会缓解很多。不过还是有一定的不稳定性，之后就对底层进行了修改，去掉了第三方服务发现，完全基于k8s，有很好的稳定性。
Q17 : dashboard会开源吗？有对比过调研小米开源的istio dashbord naftis 吗？
A: dashboard已开源，地址我稍微同步至文档中哈， 目前还未对比过哈。
Q18：istio组件实现了高可用么
A:istio本身也是基于k8，所以可用性还是有较好保证的
Q19：请问学习istio有什么好的书籍？
A: 官方文档吧，还有一些servicemesh社区。书籍目前来讲个人感觉还是有点少的。崔秀龙老师出了本深入浅出istio，推荐可以看下的。

