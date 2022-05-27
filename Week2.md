# C
[用十分鐘瞭解《如何避免寫出悲劇的 C 語言》](https://www.slideshare.net/ccckmit/c-58955508)
[直播](https://www.facebook.com/ccckmit/videos/2738410292969713)
```
#include <stdio.h>
#include <stdlib.h>
double* add(double *a, double *b, int n) {
  double*c=malloc(sizeof(double)*n);
  for (int i=o; i<n; itt) cli] = ali] tbli];
  return c;
}
void print(double *a, int n) {
  for (int i=0; i<n; itt) printf("%6.2f ", a[i]);
}
int main() {
  double a[]=[1,2,3,4);
  double b[]=[4,3,2,1);
  double *c=add(a,b,4) ;
  print(c, 4);
}
```

## 指標
## malloc bug
+ 因為malloc 分配多了,容易造成記憶體縫隙過多，讓分配速度變慢,且容易造成malloc失敗狀況

+ 會發現像字串複製strcpy(a,b這樣的函數,是沒有用到malloc的。
## 修改
![](https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-18%20214521.jpg)

# CPU0
簡易32位元處理器
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20143740.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20145436.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20145158.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20145346.jpg" width="70%" height="70%" />
## ASCII 與BIG5差異
```
ASCII 0~127(B1)
BIG5 128(0~127)*255(B2)
```
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20151947.jpg" width="70%" height="70%" />

## 定址
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20153308.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20153338.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20153836.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20153924.jpg" width="70%" height="70%" />

## 指令
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20154517.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20154718.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20155741.jpg" width="70%" height="70%" />

# IA32
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20155505.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20155921.jpg" width="70%" height="70%" />

# 組合語言
## 編譯器
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20160211.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20160346.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20160449.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20160647.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20160815.jpg" width="70%" height="70%" />

>int main(void)
是符合編譯器規格的
## 優化
編譯器本身無法優化


<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20162900.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20163417.jpg" width="70%" height="70%" />

<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20193257.jpg" width="70%" height="70%" />

<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20193438.jpg" width="70%" height="70%" />

# 組譯器
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20195025.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20195303.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20195433.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20195647.jpg" width="70%" height="70%" />

# 連結與載入
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20202819.jpg" width="70%" height="70%" />
<img src="https://github.com/cabdy1735/sp110b/blob/master/w2_picture/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-05-27%20203103.jpg" width="70%" height="70%" />