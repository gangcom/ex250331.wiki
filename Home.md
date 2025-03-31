Welcome to the ex250331 wiki!
* #include <stdio.h>
* int main()
* {
* 	printf("%d + %d = %d\n", 1, 2, 3);
* }
* #include <stdio.h>
* int main()
* {
* 	printf("%d + %d = %d\n", 1, 2, 3);
* 	printf("%d + %d = %d\n", 1, 2, 1+2);
* }
* **위에 두개 다 같음**

* #include <stdio.h>
* int main()
* {
* 	int n1 = 1;
* 	int n2 = 2;
* 	printf("%d + %d = %d\n", 1, 2, 3);
* 	printf("%d + %d = %d\n", 1, 2, 1 + 2);
* 	printf("%d + %d = %d\n", n1, n2, n1+n2);
* }
* #include <stdio.h>
* int main()
* {
* 	int n1 = 1;
* 	int n2 = 2;
* 	printf("%d + %d = %d\n", 1, 2, 3);
* 	printf("%d + %d = %d\n", 1, 2, 1 + 2);
* 	printf("%d + %d = %d\n", n1, n2, n1+n2);
* 	int result = n1 + n2;
* 	printf("%d + %d = %d\n", n1, n2, result);
* }
* 위에 두개도 같지만 밑에 있는것은 미리 계산 했기에 또 할 필요가 없다는게 차이점
***
* #include <stdio.h>
* int main()
* {
* 	int n = 10;
* 
* 	printf("%d , %d\n", sizeof(int), sizeof(n));
* }
* sizeof는 크기를 구함 ( 바이트 )

*** 
* **수치 형식은 정수랑 실수 두개로 나뉨**
* char, short, int, long, float, double (1B, 2B, 4B, 4B, 4B, 8B)

* #include <stdio.h>
* int main()
* {
* 	char c = 10;
* 	short s = 10;
* 	int n = 10;
* 	long l = 10;
* 	float f = 10;
* 	double d = 10;
* 
* 	printf("%d , %d\n", sizeof(char), sizeof(c));
* 	printf("%d , %d\n", sizeof(short), sizeof(s));
* 	printf("%d , %d\n", sizeof(int), sizeof(n));
* 	printf("%d , %d\n", sizeof(long), sizeof(l));
* 	printf("%d , %d\n", sizeof(float), sizeof(f));
* 	printf("%d , %d\n", sizeof(double), sizeof(d));
* }


