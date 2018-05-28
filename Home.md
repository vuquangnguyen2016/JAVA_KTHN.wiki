## Buoi 1 - JAVA - Introduction
[VIDEO HUONG DAN](https://www.youtube.com/watch?v=wuodKm1XWWE)

[VIDEO HUONG DAN](https://www.youtube.com/watch?v=--GSCauCBlM)
1. Moi truong phat trien
  * Cai Eclipse
  * Cai JDK va JRE
2. ### Bat dau Project

 1. *Nhắc lệnh* Ctrl+Spacebar -> Gõ
 2. *JFrame*
  * New -> JFrame
  * AbsoluteLayout
  * getText(): NHAP TEXT
  * setText(): Xuat ra mang hinh
  * Kieu du lieu: int, double
  * Doi String -> Integer = Integer.parseInt(string);
  * Xuat = setText(String.format("%f",number)
```java
public void actionPerformed(ActionEvent e) {
				double a,b,ketqua;
				a=Double.parseDouble(txtso1.getText());
				b=Double.parseDouble(txtso2.getText());				
				ketqua=a*b;
				txtketqua.setText(String.format("%f", ketqua));
			}



```

```java

// XUAT HO TEN
JButton btnxuat = new JButton("xuat");
		btnxuat.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				String hoten=txthoten.getText();
				lblketqua.setText("CHAO"+hoten+"CAM ON");
			}
		});
		btnxuat.setBounds(119, 146, 89, 23);
```
 

 ## BUOI 2 - KIEU DU LIEU
```java

package thucHanh;

public class Vd2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int a=1, b=2;
		float c;
		c = (float)a/b;
		System.out.println("c = "+c);
	}

}
``` java
/* CHUYEN DOI KIEU DU LIEU */
package thucHanh;

public class Vd1 {

	public static void main(String[] args) {
		int a=5;
		float b;
		b=a; //ngam dinh
		System.out.println("b = "+b);
		
		long x;
		double y=1.5;
		x = (long) y;  //tuong minh
		System.out.println("x = "+x);
		
		short c;	//2byte
		int d=15;	//4byte
		c=(short)d;
		System.out.println("c = "+c);

		short m;	//2byte
		int n=32769;	//4byte
		m=(short)n;
		System.out.println("m = "+m);
	}

}
```


#### BufferReader in Java Console
```java
package thucHanh;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Vd3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String hoTen;
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		System.out.print("Nhap ho ten: ");
		try {
			hoTen = br.readLine();
			System.out.println("Chao ban "+hoTen+" den voi lap trinh Java Console!");
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

}
```java
// TINH CHU VI VA DIEN TICH HINH TRON
package thucHanh;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Vd4_HinhTron {

	public static void main(String[] args) {
		float bk,cv,dt;
		final float PI=3.14f; //3.14 la kieu double -> chuyen double -> float: 3.14f hoac (float)3.14
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		System.out.print("Nhap ban kinh: ");
		try {
			bk = Float.parseFloat(br.readLine());
			//cv = bk*2*(float)3.14;
			//dt = bk*bk*3.14f;
			cv = bk*2*PI; // tinh chu vi
			dt = bk*bk*PI; // tinh dien tich
			System.out.println(String.format("Chu vi: %.2f, Dien tich: %.2f",cv,dt));
		} catch (NumberFormatException e) { // kiem  dinh so nhap vao co dung khong
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace(); // kiem dinh nhap vao
		}
	}

}
```

#### Scanner -> Input
```java
import java.util.Scanner;


public class vidu3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		final float pi=3.14f;
		float bk,dt,cv;
		Scanner scan = new Scanner(System.in);
		System.out.println("NHAP BAN KINH = ");
		bk=scan.nextFloat();
		cv = 2*pi*bk;
		dt=pi*bk*bk;
		System.out.println(String.format("CHU VI  =  %.4f, Dien tich  = %.4f",cv,dt));
		
		
	}

}
```

#### Scanner String
```java
import java.util.Scanner;


public class vidu3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		final float pi=3.14f;
		float bk,dt,cv;
		String ten;
		Scanner scan = new Scanner(System.in);
		
		System.out.println("NHAP TEN = ");
		ten=scan.nextLine();
		System.out.println("CHAO BAN "+ ten +" DA DEN DAY VOI TOI");
		
		System.out.println("NHAP BAN KINH = ");
		
		bk=scan.nextFloat();
		cv = 2*pi*bk;
		dt=pi*bk*bk;
		System.out.println(String.format("CHU VI  =  %.4f, Dien tich  = %.4f",cv,dt));
		
		
	}

}
```
## BUOI 3
```java
// TINH TOAN TREN JAVA
// TOAN TU
package thucHanh;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Vd2 {

	public static void main(String[] args) {
		//nam nhuan : la nam chia het cho 400 hoac la nam chia het 4 va khong chia het cho 100
		//-> nam nhuan thi thang 2 co 29 ngay va nam co 366 ngay
		int nam;
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		System.out.print("Nhap nam: "); //2000
		try {
			nam = Integer.parseInt(br.readLine());
			if(nam%400==0 || (nam%4==0 && nam%100!=0))
				System.out.println(String.format("Nam %d la nam nhuan",nam));
			else
				System.out.println(String.format("Nam %d khong phai nam nhuan",nam));
		} catch (NumberFormatException e) {
			System.out.println("So nhap khong hop kieu");
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

}

```