Pattern 클래스의 재사용

 * Instances of this class are immutable and are safe for use by multiple
 * concurrent threads.  Instances of the {@link Matcher} class are not safe for
 * such use.

Pattern 클래스는 thread-safety. Matcher 클래스는 그렇지 않음

RomanNumerals 10 100000 로 비교시 대략 5~6배 정도의 실행 시간차


    5.52398998 μs.
    1.6807212 μs.
    1.93415877 μs.
    1.6090428 μs.
    2.56688554 μs.
    1.4108975 μs.
    1.24433408 μs.
    1.17162939 μs.
    1.9976853 μs.
    1.33437443 μs.

    1.11966598 μs.
    0.20605572 μs.
    0.34229837 μs.
    0.37633997 μs.
    0.47929188 μs.
    0.43414804 μs.
    0.37310879 μs.
    0.38510788 μs.
    0.28935356 μs.
    0.24865737 μs.
