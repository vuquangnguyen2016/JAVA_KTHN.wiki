## Buoi 1 - JAVA - Introduction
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
package thucHanh;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Scanner;

public class Vd4_HinhTron {

	public static void main(String[] args) {
		float bk,cv,dt;
		final float PI=3.14f;
		//BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		Scanner scan = new Scanner(System.in);
		System.out.print("Nhap ban kinh: ");
		try {
			//bk = Float.parseFloat(br.readLine());
			bk = scan.nextFloat();
			//cv = bk*2*(float)3.14;
			//dt = bk*bk*3.14f;
			cv = bk*2*PI;
			dt = bk*bk*PI;
			System.out.println(String.format("Chu vi: %.2f, Dien tich: %.2f",cv,dt));
		} catch (NumberFormatException e) {
			e.printStackTrace();
		}
	}

}
```

```java
package thucHanh;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Scanner;

public class Vd3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String hoTen;
		//BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		Scanner scan = new Scanner(System.in);
		System.out.print("Nhap ho ten: ");
		//hoTen = br.readLine();
		hoTen = scan.nextLine();
		System.out.println("Chao ban "+hoTen+" den voi lap trinh Java Console!");
	}

}
```
