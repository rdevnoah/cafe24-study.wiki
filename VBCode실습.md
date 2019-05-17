## VBCode 실습 (java)

### 목표

- **VBCode를 활용하여 정수형 데이터를 압축하는 것이 얼마나 데이터의 양을 줄일 수 있는지 직접 확인한다.**

- **depression이 제대로 동작하는지 확인한다.**

  

### 과정

1. 단순히 1부터 순차적으로 1씩 증가하는 정수열을 out.txt 파일에 써둔다. 데이터는 매 13번째 정수마다 \n을 입력하여 br.readLine()이 메모리 부족을 일으키지 않도록 한다.
2. 데이터를 얼추 넣어 총 204MB의 크기를 갖는 out.txt파일을 생성하였다. 이를 아래의 encode 로 압축하여 encoded.txt라는 파일에 byte 로 쓴다.
3. 다시 encoded.txt를 읽어들여, depression을 진행하였을 때, 데이터가 정확히 복구되는지 확인한다.

아래는 VBCode.java이다[^1] 

~~~java
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;

public class VBCode {
	 private static byte[] encodeNumber(int n) {
	        if (n == 0) {
	            return new byte[]{0};
	        }
	        int i = (int) (Math.log(n) / Math.log(128)) + 1;
	        byte[] rv = new byte[i];
	        int j = i - 1;
	        do {
	            rv[j--] = (byte) (n % 128);
	            n /= 128;
	        } while (j >= 0);
	        rv[i - 1] += 128;
	        return rv;
	    }

	    public static byte[] encode(List<Integer> numbers) {
	        ByteBuffer buf = ByteBuffer.allocate(numbers.size() * (Integer.SIZE / Byte.SIZE));
	        int last = -1;
	        for (int i = 0; i < numbers.size(); i++) {
	            Integer num = numbers.get(i);
	            if (i == 0) {
	                buf.put(encodeNumber(num));
	            } else {
	                buf.put(encodeNumber(num - last));
	            }
	            last = num;
	        }

	        buf.flip();
	        byte[] rv = new byte[buf.limit()];
	        
	        
	        buf.get(rv);
	        return rv;
	    }

	    public static List<Integer> decode(byte[] byteStream) {
	        List<Integer> numbers = new ArrayList<Integer>();
	        int n = 0;
	        int last = -1;
	        boolean notFirst = false;
	        for (byte b : byteStream) {
	            if ((b & 0xff) < 128) {
	                n = 128 * n + b;
	            } else {
	                int num;
	                if (notFirst) {
	                    num = last + (128 * n + ((b - 128) & 0xff));

	                } else {
	                    num = 128 * n + ((b - 128) & 0xff);
	                    notFirst = true;
	                }
	                last = num;
	                numbers.add(num);
	                n = 0;
	            }
	        }
	        return numbers;
	    }
}

~~~



## 결과

- 사실 이 실습 전에 예행으로 진행한 적이 있는데, byte로 저장하지 않고 나온 GAP의 byte값을 그대로 String으로 저장하는 바보같은 짓을 하였다. 결국 모든 숫자는 인접한 수끼리 1씩 차이나므로 -127이 저장되었고, 이를 String으로 출력하였으므로, 단순한 String의 길이 변화에 따라 Compression 된 것 뿐이었다. 그 때는 204MB의 파일이 대략 134MB의 파일로 Compression되었다. 하지만 InputStream과 OutputStream을 활용하여 byte단위로 압축하였을 때는, 놀라운 결과가 나왔다.
총 50MB의 크기를 가진 파일을 압축 시도했고, <br>
![스크린샷_2019-05-06_오후_9.10.05](uploads/fbb61d0dfc73e75497faa1ef66800075/스크린샷_2019-05-06_오후_9.10.05.png)


결국 7.7MB의 파일로 압축할 수 있었다. 비율로 따지면 놀라운 결과이다. 한번의 실습을 통해, 압축의 효율을 몸소 느낄 수 있었다.<br>

![스크린샷_2019-05-06_오후_9.08.03](uploads/ce5adaf0aa25e4c68ddf7c2d328aef97/스크린샷_2019-05-06_오후_9.08.03.png)




## 의문점
- 책의 설명에 따르면 4byte의 데이터를 필요없는 오버헤드를 삭제한 byte로 바꾸어서 저장하는 것이다. ~~그런데 이 코드의 경우 java가 자동으로 byte를 오버헤드를 자른 체로 encoded.txt에 저장한 것인지 정확히 이해할 수 없었다.~~[^2]








_ _ _

[^1]: [https://gist.github.com/zhaoyao/1239611](https://gist.github.com/zhaoyao/1239611) 의 코드를 활용하였으며, 필요한 부분은 수정하여 사용하였다.
[^2]: 1바이트 단위씩 파일을 읽고 쓰는 FileInputStream과 FileOutputStream을 활용하는 것으로 해결할 수 있었다.