Static Library와 Shared Library에 대해서 배웠다. 수업시간에는 Static Library와 Dynamic Library를 배워서 Shared Library가 다른건줄알았는데 수업을 다 듣고나니까 Shared Library와 Dynamic Library는 같았다. 그래서 한번 정리를 해보려고한다.

우선 Static Library와 Shared Library는 User Library로써 유저가 따로 만든 라이브러리이고 이것은 include를 해주어야 사용할 수 있는 것 즉 코딩할 때 필요한 라이브러리라고 선생님께서 알려주셨다. 그러면 Static Library와 Shared Library가 무엇인지를 알아야하는게 먼저이다. 

1.Static Library?
정적 라이브러리라고도 불리는 Static Library을 선생님은 여러 나라을 통해서 설명해주셨다. 그것은 한 나라에서 자신의 언어를 다른 언어로 직접 작문을 해서 다른 나라로 직접 보내는 것이었는데 이것을 다르게 얘기하자면 프로세서안에서 코드를 다른 코드로 바꾼 다음에 넘겨주는거라고 할 수 있다. 즉 내부에서 다 처리하고 다음으로 넘긴다는 것인데 이것에 문제점은 Static Library이 오류로 인해 죽거나 하면 그 안에 있는 다른 스레드나 프로세서에 피해를 줄 수 있다는 것이 단점이다. 또 직접 하나하나에 다 라이브러리를 넣기에 크기가 커진다는 단점들도 있다. 하지만 Static Library는 컴파일 후 이미 안에 첨부되어있기에 라이브러리 파일을 지워도 main이 실행한다.

2. Shared Library?
공유 라이브러리인 Shared Library는 Static Library랑 다르게 공통의 라이브러리를 모아두고 거기서 필요한 것을 가져가는 형태이다. 장점은 Static Library에 비해는 파일 크기가 커지지않고 죽어도 Shared Library만 죽을테니 다른 것들에게 피해를 줄 염려가 없는 것이 장점이다. 하지만 문제는 Shared Library가 죽어도 다른 것에 피해가 없다는 것은 서로 독립적이다는 뜻이다. 즉 Shared Library가 없다면 라이브러리를 꺼내올 수 도없다.

3. 각자의 사용분야 
이제 간단하게 공유 라이브러리와 정적 라이브러리를 알게되었는데 이것은 장단점이 분명하기에 사용하는 곳이 많이 갈린다. 예를 들어서 APP같은 경우에는 Static Library를 자주 쓴다. 이유는 앱은 빨라야한다. Shared Library는 다른 프로세서로 봐야하기에 다른 프로세서를 왔다갔다한다는 것은 CPU를 왔다갔다해야한다. 즉 그동안의 시간이 길어진다는 것이다. 그래서 자신의 프로세서에서 다 처리를 하려면 Static Library를 써야한다. 하지만 OS같은 경우에는 Shared Library이다. 왜냐하면 Static으로 했다가 다른 것들도 사망한다면 OS로써는 그것은 큰 문제를 만들 수 있다. 이와같은 이유로OS는 Shared를 선호한다.