## 이클립스 

* 이클립스 작업시작하기
 1.  ctrl + n / java project 검색후 열기 / ctrl + n 후 class 검색후 열기
 2.  스타트 public static void main(String[] args){
 
```
public class helloWorld {
	public static void main(String[] args) {
		System.out.println("Hello world");
		System.out.println("What the fuck you doing?");
		System.out.println("my name is jisupu");				
	}	
}
```
* 구구단 구현1. `public static void main(String[] args) {`  / 재생키는 ctrl + f11
2. 주석추가 // 2단3. System.out.println(2 * 1);
4. 줄 복사 단축키 : ctrl + alt + 위,아래 방향키
5. 줄 아래로 이동시키기 : alt + 위, 아래 방향키
6. 주석처리 : ctrl + /
7. 변수처리 int result
 ```	        // 4단
 System.out.println("4단");
int result = 4 * 1;
System.out.println(result);
```
8. int로 변수 저장시 숫자값만 이용가능하다.
9. 사용자값 입력 
```               
import java.util.Scanner;  첫줄
Scanner scanner = new Scanner(System.in);
int number = scanner.nextInt();
System.out.println(number * 1); 
```
10.반복문 구현
```
int i = 1;
while(i < 10) {
System.out.println(6 * i);
i = i + 1;
}
```
11. 반복문에는 while문과 for문이 있다. 아래는 for문이다.
    추가적으로 j++는 j+1과 같은 뜻이다.
```
for(int j = 1; j< 10; j++) {
			System.out.println(7 * j);
			
		}
```
11.사용자값 입력과 if 구문 else 구문 사용하기
```
		System.out.println("구구단 중 출력할 단은? : ");
		Scanner scanner = new Scanner(System.in);
        int number = scanner.nextInt();
		System.out.println("사용자가 입력한 값은 : " + number);
		
		if (number < 2) {
			System.out.println("값을 잘못 입력했습니다.");
			} else if (number > 9) {
				System.out.println("값을 잘못 입력했습니다.");
			} else {	for(int i = 1; i < 10; i++) {
				System.out.println(number * i);
				
			}
			}
```
12. 배열로 구구단 다시 구현하기
```
public class gugudan {
	public static void main(String[] args) {
		int[] result = new int[9];
		for(int i = 0; i < result.length; i++) {
			result[i] = 2 * (i + 1);
		}
		for(int i=0; i < result.length; i++) {
			System.out.println(result[i]);
		}
		
		result = new int[9];
		for(int i = 0; i < result.length; i++) {
			result[i] = 3 * (i + 1);
		}
		for(int i=0; i < result.length; i++) {
			System.out.println(result[i]);
		}
```
