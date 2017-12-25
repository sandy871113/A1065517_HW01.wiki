Welcome to the A1065517_HW01 wiki!
#include <stdio.h>
#include <stdlib.h>

int main()
{
	int a = 3;
	float b = 5.5;
	printf ("%d\n",a+b);
	printf ("%d\n",a-b);
	printf ("%d\n",a*b);
	printf ("%d\n",a/b);

	printf ("%f\n",a+b);
	printf ("%f\n",a-b);
	printf ("%f\n",a*b);
	printf ("%f\n",a/b);
	/*以整數輸出兩者計算的結果都和解答不一樣，除了a/b外其餘3個都顯示0，而以浮點數輸出則為正確解答
	a/b的答案是四捨五入至小數點第六位後的結果。

	可能是因為運算時會將型別小的數值轉成型別大的數值。浮點數型別>整數型別，
	而產生的計算結果是浮點數型別，因此直接用整數型別輸出時無法取得正確的數字。
	https://zhidao.baidu.com/question/178895390237026844.html?qbl=relate_question_1
	http://programming.im.ncnu.edu.tw/Chapter5.htm
	http://www.csjh.kl.edu.tw/~t058/100teach/clang13/clang13/clang13.htm
	*/
}``