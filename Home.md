600851475143의 소인수 중에서 가장 큰 수를 구하세요.(form http://euler.synap.co.kr) 코드입니다.

```
public class MaxSosu {
    public static void main(String[] args) {
        String numStr = "600851475143";
 
        long num = Long.valueOf(numStr);
        long limitNum = Long.valueOf(numStr);
        int k = 0;
        int i = 2;
        while (i <= limitNum) {
 
            long rsult = num / i;
            long remain = num % i;
            if (remain == 0) {
                System.out.println("rsult " + rsult + " ==== " + i);
                num = rsult;
                k = i;
                // break;
            } else {
                i++;
            }
            if (rsult < 1) {
                break;
            }
        }
        System.out.println("max num === " + k);
    }
}
```