https://docs.bytewax.io/stable/guide/getting-started/polling-input-example.html

# Data Source

https://github.com/bytewax/awesome-public-real-time-datasets?tab=readme-ov-file

bytewax 에서는 위의 사이트에서 real time dataset 들로 활용할만한 것들을 정리해놓았음. 
그런데 몇몇 애들의 api 를 보면 GET 요청을 통해 polling 해야하는 애들이 존재함. 
그렇기에 어떻게 이를 input source 로 만들 수 있을지에 대한 고민이 되었음. 

# Creating Polling Dataflow

Bytewax 로 polling 을 사용한 simple dataflow 를 만드는 법에 대해 알아볼 것. 

Polling 은 데이터 처리 관점에서 정기적으로, 반복적으로 데이터 소스에게 query 해서 새로운 데이터가 있는지 업데이트가 있는지 확인하는 것을 말함. 
자주 업데이트가 있지만 consume 할 수 있는 stream 이 없는 경우에 유용. 

본 예제에서는 Hacker News API 로부터 데이터를 가져와서 가공하는 dataflow 를 만들어볼거임. 공개적으로 접근가능한 hacker news api 를 poll 할거고 stream 으로 가공할거임. 

# Setup

SimplePollingSource 는 custom connector 들을 만들때 사용할 수 있는 base class 임. HNSource 를 SimplePollingSource 를 상속해서 정의함. 
HackerNews API 로부터 최신 item 가져와서 처리할거임. 

원리는 이렇다. 해당 url 에서 max item 을 api 로 제공하고있음. 그것을 15초 간격으로 polling 해서 update 를 확인할거임. 
그 업데이트가 있으면 우리가 처리할 item 의 갯수는 max_item - old_max_item 개임. 각 item 의 id 를 worker 에 분배해서 metadata 를 다운로드 하도록 함. 

