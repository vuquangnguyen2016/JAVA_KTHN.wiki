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



