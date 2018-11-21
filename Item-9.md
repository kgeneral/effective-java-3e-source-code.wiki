try-catch-finally 의 한계
- 코드짤때, close 할 자원의 종류 개수만큼 로직이 nested 되는 경우가 많음
- java7 의 AutoCloseable 과 함께 제공되는 try-with-resource 사용을 추천

[try-catch-finally 예시](https://github.com/kgeneral/effective-java-3e-source-code/blob/master/src/effectivejava/chapter2/item9/tryfinally/Copy.java)

[try-with-resource 예시](https://github.com/kgeneral/effective-java-3e-source-code/blob/master/src/effectivejava/chapter2/item9/trywithresources/Copy.java)