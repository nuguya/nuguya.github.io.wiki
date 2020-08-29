![](https://lh3.googleusercontent.com/proxy/Y1iGx6SowGZSxx0A_Onzod2KtAkkMRcIWyYBFTnngVHHzGQqEkePhVFod-6JAl2_aVXgv8g_EP7uJszQKJjgDL-L1heangTyKbSdG7gExNh3-jbq)

힙 메모리에서 GC가 사용하는 객체와 사용하지 않는 객체를 판별하고 사용하지 않는 객체는 메모리 할당을 해제함

### Step 1. Marking
메모리를 검사하여 사용하는 부분과 사용하지 않는 부분을 체크함

### Step 2. Normal Deletion
사용하지 않는 객체의 메모리를 삭제함, 이 때 삭제된 빈 공간에 새로운 객체에 대한 메모리를 할당

### Deletion with Compact
메모리의 빈공간을 없애기 위해 앞에서부터 메모리를 재정렬함으로써 새로운 메모리 할당에 대한 접근성과 속도를 향상 시킬 수 있다.


![](https://lh4.googleusercontent.com/RlpxXx62qN0d3x6uc2qlfOYv9SfS9DX-XZYSCJn_pXIbyuSGTxdSjx8mc4nH7H7A57EuE6qnqyryLqpDUANhlsL0nNnWc6HuHtQp1c4k3meXE1kJLppHAu5Br3_CIdoOw4SQSqrI=w1200-h630-p-k-no-nu)

### 1. Young Generation
새로운 할당된 객체들의 메모리를 저장하고 이 곳에서 aging을 관리, 이 곳이 가득차면 Minor GC가 수행, 살아남은 객체들은 aging 됨

### 2. Stop the World
Minor GC가 수행될 때 GC가 완료되기 전까지 모든 스레드의 동작을 정지함, 그렇기 때문에 GC를 수행하는 행위는 상당히 무거운 작업임을 명심하고 직접 호출을 남용하면 안된다!

### 3. Old Generation
오래살아남은 객체들이 이곳에 저장되는데 Young Generation에서 Threshold 값을 넘긴 객체들이 이곳으로 이동됨, Old Generation 에서는 Major GC가 발생.
Major GC 역시 Stop the world로 수행됨

### 4. Permanent Generation
어플리케이션에서 사용하는 클래스와 메소드의 메타데이터가 저장되는 공간으로 더 이상 클래스를 사용하지 않을 때 Full GC 가 동작

## GC 동작과정
1. 새로 할당된 객체들은 eden 영역에 생성, survivor 영역은 비어있는 채로 시작
2. eden 영역이 가득차면 Minor GC 수행, 참조중인 객체들은 first Survivor 영역으로 이동하고 eden 영역이 클리어될 때 비참조 객체들을 정리함
3. 다시 한 번 Minor GC가 수행되면 동일한 동작을 수행하면서 first Survivor 영역에서 살아남은 객체들은 second Surivor 영역으로 이동, 이 때 age 값을 증가 시킴, eden 영역이 클리어 될 때 이동 한 survivor 영역도 클리어됨
4. 2,3번 동작이 계속되면서 객체의 age가 threshold 값을 넘길 시 Old Generation으로 이동함 이를 Promotion 이라 한다.



[오라클 가비지 컬렉터](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#RequiredSoftware)

[네이버 가비지 컬렉터](https://d2.naver.com/helloworld/1329)