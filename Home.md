## 제목
여기는 본문

* 리스트 1
* 리스트 2

> 여기는 인용문입니다

```
public class Main {
 
	public static int a;
	public static void main(String[] args) throws IOException {
 
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		StringBuilder sb = new StringBuilder();
		HashMap<Integer,Integer> set = new HashMap<Integer,Integer>();
		int N = Integer.parseInt(br.readLine());
		int[] arr= new int[N];
		for(int i=0; i<N; i++) {
			StringTokenizer st = new StringTokenizer(br.readLine());
			arr[i]=Integer.parseInt(st.nextToken());
		}
		Arrays.sort(arr);
		int sum=0;
		int cnt=0;
		for(int i=0; i<N; i++) {
			sum += arr[i];
			set.put(arr[i],cnt);
		}
		int[] arr2=new int[set.size()];
		for(int i=0; i<N; i++) {
				if(set.containsKey(arr[i])) {
					set.put(arr[i],cnt);
					cnt++;
				}
			
		}
		//Arrays.sort(arr2);
		sb.append(sum/N).append('\n').
		append(arr[N/2-1/2]).append('\n').
	//	append(arr2[N]).append('\n').
		append(arr[N-1]-arr[0]);
		
		
		
	}
}
```