VM 기반 언어에서 memory leaking 이 발생할수 있는 경우에 대한 설명

예제 코드는 visualvm 으로 구동


- 기존 pop()

![](https://github.com/kgeneral/effective-java-3e-source-code/raw/master/image/item7/legacy_pop.png)


- pop() + null marking

![](https://github.com/kgeneral/effective-java-3e-source-code/raw/master/image/item7/pop_with_null_marking.png)
