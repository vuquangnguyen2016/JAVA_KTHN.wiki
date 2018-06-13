## Buoi 1 - JAVA - Introduction
[VIDEO HUONG DAN](https://www.youtube.com/watch?v=wuodKm1XWWE)

[VIDEO HUONG DAN](https://www.youtube.com/watch?v=--GSCauCBlM)


[![JAVA](http://img.youtube.com/vi/VAxbv0M7-Ow/0.jpg)](http://www.youtube.com/watch?v=VAxbv0M7-Ow "LAP TRINH JAVA")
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

```java
// PHAN BAI LAM 

import java.util.Scanner;

public class namnhuan {
	public static void main(String[] args) {
		int nam;
		Scanner scan = new Scanner(System.in);
		System.out.println("NHAP NAM = ");
		nam = scan.nextInt();
		if (nam%400 == 0 || (nam%4==0 && nam%100!=0))
			System.out.println(String.format("NAM %d la nam nhuan",nam));
		else
			System.out.println(String.format("NAM %d khong la nam nhuan",nam));
	}

}
```

```java
package thucHanh;

import java.util.Scanner;

public class Vd2 {

	public static void main(String[] args) {
		int so;
		Scanner scan = new Scanner(System.in);
		System.out.print("Nhap mot so (0-3): ");
		so = scan.nextInt();

		String cs = "";

		//dang 1: if...
//		if(so==0)
//			cs = "khong";
//		if(so==1)
//			cs="mot";
//		if(so==2)
//			cs="hai";
//		if(so==3)
//			cs="ba";
//		if(so<0 || so>3)
//			cs="khong biet";

		
		//dang 2: if...else...
//		if(so==0)
//			cs="khong";
//		else
//			if(so==1)
//				cs="mot";
//			else
//				if(so==2)
//					cs="hai";
//				else
//					if(so==3)
//						cs="ba";
//					else
//						cs="khong biet";

		//dang 3: if...else if...else...
		if(so==0)
			cs="khong";
		else if(so==1)
			cs="mot";
		else if(so==2)
			cs="hai";
		else if(so==3)
			cs="ba";
		else
			cs="khong biet";
		
		System.out.println("Chu so la: "+cs);
	}

}
```

```java

// THUC HANH NHAP TIM SO LON NHAT

import java.util.Scanner;


public class Solonnhat {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner scan = new Scanner(System.in);
		int a,b,c,max=0;
		
		
			
			System.out.print("NHAP GIA TRI  a = ");
			a = scan.nextInt();
			
			System.out.print("NHAP GIA TRI  b = ");
			b = scan.nextInt();
			
			System.out.print("NHAP GIA TRI  c = ");
			c = scan.nextInt();
	
			if (max <= b)
				max = b;
			if (max <= c)
				max = c;
			System.out.println(String.format("SO LON NHAT là %d", max));
	}
	
}
```

```JAVA
package thucHanh;

import java.util.Scanner;

public class Vd2 {

	public static void main(String[] args) {
		int so;
		Scanner scan = new Scanner(System.in);
		System.out.print("Nhap mot so (0-3): ");
		so = scan.nextInt();

		String cs = "";

		//dang 1: if...
//		if(so==0)
//			cs = "khong";
//		if(so==1)
//			cs="mot";
//		if(so==2)
//			cs="hai";
//		if(so==3)
//			cs="ba";
//		if(so<0 || so>3)
//			cs="khong biet";

		
		//dang 2: if...else...
//		if(so==0)
//			cs="khong";
//		else
//			if(so==1)
//				cs="mot";
//			else
//				if(so==2)
//					cs="hai";
//				else
//					if(so==3)
//						cs="ba";
//					else
//						cs="khong biet";

		//dang 3: if...else if...else...
//		if(so==0)
//			cs="khong";
//		else if(so==1)
//			cs="mot";
//		else if(so==2)
//			cs="hai";
//		else if(so==3)
//			cs="ba";
//		else
//			cs="khong biet";

		//dung switch
		switch(so) {
			case 0:
				cs="khong";
				break;
			case 1:
				cs="mot";
				break;
			case 2:
				cs="hai";
				break;
			case 3:
				cs="ba";
				break;
			default:
				cs="khong biet";
				break;
		}
		System.out.println("Chu so la: "+cs);
	}

}
```
```java
// SO TIEN DIEN
import java.util.Scanner;


public class tiendien {
	public static void main(String[] args) {
		//1: 0 - 50 : 1388
		// 2: 51 - 100: 1433
		// 3: 101- 200: 1660
		// 4: 201 - 300: 2082
		// 5: 301 - 400: 2324
		//6 : 401 - infinity: 2399
		
		int kwh,tien;
		Scanner scan = new Scanner (System.in);
		System.out.println("Nhap so kWh = ");
		kwh = scan.nextInt();
		if (kwh >=0 && kwh <=50)
			tien = 1388 * kwh;
		else if (kwh <=100)
			tien = 1433*kwh;
		else if (kwh <=200)
			tien = 1600*kwh;
		else if (kwh <=300)
			tien =2082*kwh;
		else if (kwh <=400)
			tien = 2324*kwh;
		else
			tien = 2399*kwh;
		System.out.println(String.format("So tien = %d",tien));
			
		
		
	}

}
```

```java
import java.util.Scanner;


public class thattinh {
	public static void main(String[] args) {
		int tinh;
		Scanner scan = new Scanner(System.in);
		System.out.println("NHAP Chi so tinh yeu");
		String ketqua="";
		tinh=scan.nextInt();
		switch (tinh) {
		 
		case 0: 
			ketqua="May chua biet yeu";
			break;
		case 1: 
			ketqua="may con con nit thoi!";
			break;
		case 2:
			ketqua="Moi yeu a! Thoi tim hieu nguoi may thich di!";
			break;
		case 3:
			ketqua="Cung ngon! Ca nay tao chua co ranh!";
			break;
		case 4:
			ketqua="cung duoc duoc! Rang co gang di nha!";
			break;
		case 5:
			ketqua="Sau mot thoi gian yeu duong vay? May biet hon gi nua khong?";
			break;
		case 6:
			ketqua="Trong vong 2 thang nua tui may dung co manh dong nha!";
			break;
		case 7:
			ketqua="co tinh yeu nhung con su nghiep nua do may! An yeu hoai!";
			break;
		case 8:
			ketqua="Chuc tui may tram nam hanh phuc";
			break;
		case 9: 
			ketqua="Thoi tao chua den trinh do nay! Tao chi biet tui may yeu nhau qua muc roi";
			break;
		case 10:
			ketqua="Dinh cao cua tinh yeu! Tao ham mo tui may!";
			break;
		default:
			ketqua="Tui may lam cai gi the!";
			break;			
			
		}
		 System.out.println("Ket qua tinh yeu cua 2 dua la "+ketqua);
		
		
	}
}
```


# Bai 05 - JAVA - for loop
```java
		btnTinhS.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent arg0) {
				int n;
				double x, A1,A2;
				n = Integer.parseInt(txtN.getText());
				x = Double.parseDouble(txtX.getText());
				
				A1=1;
				for(int i=1; i<=n; i++)
					A1*=(x*x + x + 1);

				A2=1;
				for(int i=1; i<=n; i++)
					A2*=(x*x - x + 1);
				
				txtS.setText(String.format("%f", A1+A2));
			}
		});


```
```java
		btnTinhS.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent arg0) {
				int n;
				double x, S;
				n = Integer.parseInt(txtN.getText());
				x = Double.parseDouble(txtX.getText());
				
				S=1;
				for(int i=1; i<=n; i++)
					S*=(x*x +1);
				
				txtS.setText(String.format("%f", S));
			}
		});
```

```Java
		btnKiemTra.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				int x, l;
				x = Integer.parseInt(txtX.getText());
				l=2;
				if(x>=2) {
					for(int i=2; i<=Math.sqrt(x); i++)
						if(x%i==0) {
							l++;
							break;
						}
				}
				else
					l=3;
							
				if(l==2)
					txtKetQua.setText("Là số NT");
				else
					txtKetQua.setText("Không phải số NT");
				
			}
		});



```
# BAI 06 - THU VIEN
```
package thucHanh;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class Vd1 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Date homNay = new Date();
		System.out.println("Hom nay : "+homNay);
		
		SimpleDateFormat df = new SimpleDateFormat("dd/MM/yyyy");
		System.out.println("Hom nay : "+df.format(homNay));
		
		String ngay = "18/12/1993";
		try {
			Date ngaySN = df.parse(ngay);
			System.out.println("Ngay sinh : "+ngaySN);
		} catch (ParseException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}

```

### THU VIEN CALENDAR
```java
package thucHanh;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;

public class Vd1 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Date homNay = new Date();
		System.out.println("Hom nay : "+homNay);
		
		SimpleDateFormat df = new SimpleDateFormat("dd/MM/yyyy");
		System.out.println("Hom nay : "+df.format(homNay));
		
		String ngay = "18/12/1993";
		try {
			Date ngaySN = df.parse(ngay);
			System.out.println("Ngay sinh : "+ngaySN);
			
			Calendar lich = Calendar.getInstance();
			lich.setTime(ngaySN);
			
			int day, month, year;
			day = lich.get(Calendar.DAY_OF_MONTH);
			month = lich.get(Calendar.MONTH);
			year = lich.get(Calendar.YEAR);
			
			System.out.println(String.format("day = %d",day));
			System.out.println(String.format("month = %d",month));
			System.out.println(String.format("year = %d",year));
		} catch (ParseException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}
```

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;
import java.util.Scanner;




public class bai6 {

	public static void main(String[] args) {
		
		// TODO Auto-generated method stub
		Date homnay= new Date();
//		System.out.println("HOM NAY : "+homnay);
		
		Scanner scan = new Scanner(System.in);
		System.out.print("NGAY HOM KIA = ");
		String ngay;
		ngay =scan.nextLine();
		SimpleDateFormat df = new SimpleDateFormat("dd.MM.yyyy");
		
//		System.out.println("NGAY SINH NHAT CUA BAN LA "+ngay);
//		
//		SimpleDateFormat df = new SimpleDateFormat("yyyy.MM.dd - hh.mm.ss");
//		System.out.println("HOM NAY la ngay "+df.format(homnay));
		
	
				try {
					Date ngay_homkia = df.parse(ngay);
					System.out.println("NGAY HOM KIA LA " +df.format(ngay_homkia));
					int  thu,ngay_1, thang_1,nam_1;
					
					Calendar timhieu = Calendar.getInstance();
					timhieu.setTime(ngay_homkia);
					
					ngay_1 = timhieu.get(Calendar.DAY_OF_MONTH);
					thang_1=timhieu.get(Calendar.MONTH)+1;
					nam_1=timhieu.get(Calendar.YEAR);
					thu = timhieu.get(Calendar.DAY_OF_WEEK);
					System.out.println("THU  "+thu+" Ngay "+ngay_1+" Thang "+thang_1+" Nam "+nam_1);
							
				} catch (ParseException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
				
		
	}

}

```


## Buoi 7 - Function
``` java
package baiTap;

public class BT7_1 {
	private static double tinhS(int n, double x) {
		double S = 1;
		for(int i=1; i<=n; i++)
			S*=x*x + 1;
		return S;
	}

	public static void main(String[] args) {
		double S = tinhS(2,3);
		System.out.println("S = "+S);
		
		double S2 = Math.pow((3*3+1), 2);
		System.out.println("S2 = "+S2);
	}
}

```


```java
import java.util.Scanner;


public class Bai71 {

	
	
		
	}
  private static double tinhS(int n , double x) {
	  double  S1=1,S2=1;
	  for (int i =1;i<=n;i++)
		  S1*=(x*x+x+1);
	  for (int i =1;i<=n;i++)
		  S2*=(x*x-x+1);
	  return S1+S2;
	  
	
}
	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
		Scanner scan = new Scanner(System.in);
		
		
		double x;
		int n;
		System.out.print("nhap n  = ");
		n=scan.nextInt();		
		System.out.print("nhap x = ");
		x = scan.nextDouble();
		
//		System.out.println("S luy thua = "+tinhtong(n,x));
		System.out.println("S = S1 +S2 ="+tinhS(n,x));
	}

}

```

```java
# kiem tra tam giac

package baiTap;

import java.awt.BorderLayout;
import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.border.EmptyBorder;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;
import javax.swing.JButton;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;

public class FrmBT7_3 extends JFrame {

	private JPanel contentPane;
	private JTextField txtA;
	private JTextField txtB;
	private JTextField txtC;
	private JTextField txtTamGiac;
	private JTextField txtLoai;

	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					FrmBT7_3 frame = new FrmBT7_3();
					frame.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}

	/**
	 * Create the frame.
	 */
	private boolean laTamGiac(int a, int b, int c) {
		if(a+b>c && b+c>a && a+c>b)
			return true;
		else
			return false;
	}
	
	private String loaiTamGiac(int a, int b, int c) {
		String ltg="";
		if(a==b && b==c && c==a)
			return "Tam giác đều";
		else if(a==b||b==c||c==a)
			return "Tam giác cân";
		else if(a*a+b*b==c*c || b*b+c*c==a*a || a*a+c*c==b*b)
			return "Tam giác vuông";
		else
			return "Tam giác thường";
		
	}
	
	public FrmBT7_3() {
		setTitle("B\u00E0i t\u1EADp 7.3");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setBounds(100, 100, 369, 300);
		contentPane = new JPanel();
		contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
		setContentPane(contentPane);
		contentPane.setLayout(null);
		
		JLabel lblNewLabel = new JLabel("a");
		lblNewLabel.setBounds(75, 22, 46, 14);
		contentPane.add(lblNewLabel);
		
		txtA = new JTextField();
		txtA.setBounds(164, 19, 86, 20);
		contentPane.add(txtA);
		txtA.setColumns(10);
		
		JLabel lblNewLabel_1 = new JLabel("b");
		lblNewLabel_1.setBounds(75, 59, 46, 14);
		contentPane.add(lblNewLabel_1);
		
		txtB = new JTextField();
		txtB.setBounds(164, 59, 86, 20);
		contentPane.add(txtB);
		txtB.setColumns(10);
		
		JLabel lblNewLabel_2 = new JLabel("c");
		lblNewLabel_2.setBounds(75, 100, 46, 14);
		contentPane.add(lblNewLabel_2);
		
		txtC = new JTextField();
		txtC.setBounds(164, 97, 86, 20);
		contentPane.add(txtC);
		txtC.setColumns(10);
		
		JButton btnKiemTra = new JButton("Ki\u1EC3m tra");
		btnKiemTra.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent arg0) {
				int a, b, c;
				try {
					a =Integer.parseInt(txtA.getText());
					b =Integer.parseInt(txtB.getText());
					c =Integer.parseInt(txtC.getText());
					boolean laTG = laTamGiac(a,b,c);
					txtTamGiac.setText(laTG?"Hợp lệ":"Không hợp lệ");
					if(laTG)
						txtLoai.setText(loaiTamGiac(a, b, c));
					else
						txtLoai.setText(null);
				}catch(Exception e) {
					JOptionPane.showMessageDialog(rootPane, "Kiểu dữ liệu nhập không hợp lệ");
				}
				
			}
		});
		btnKiemTra.setBounds(125, 143, 111, 23);
		contentPane.add(btnKiemTra);
		
		JLabel lblNewLabel_3 = new JLabel("Tam gi\u00E1c");
		lblNewLabel_3.setBounds(75, 186, 79, 14);
		contentPane.add(lblNewLabel_3);
		
		txtTamGiac = new JTextField();
		txtTamGiac.setBounds(164, 183, 86, 20);
		contentPane.add(txtTamGiac);
		txtTamGiac.setColumns(10);
		
		JLabel lblNewLabel_4 = new JLabel("Lo\u1EA1i");
		lblNewLabel_4.setBounds(75, 228, 68, 14);
		contentPane.add(lblNewLabel_4);
		
		txtLoai = new JTextField();
		txtLoai.setBounds(164, 225, 140, 20);
		contentPane.add(txtLoai);
		txtLoai.setColumns(10);
	}
}
```


```java
## CODE CUA TUI

import java.util.Scanner;


public class Bai71 {

	
	
		
	
  private static double tinhS(int n , double x) {
	  double  S1=1,S2=1;
	  for (int i =1;i<=n;i++)
		  S1*=(x*x+x+1);
	  for (int i =1;i<=n;i++)
		  S2*=(x*x-x+1);
	  return S1+S2;
	  
	
}
  
  private static boolean kiemtratamgiac (double a, double b, double c) {
	 if (a+b<c || a +c <b || b+c<a  )
		 return false;
	 else
		 return true;
	
}
  
  public static String loaitamgiac(double a, double b, double c) {
	  if (a==b && a==c&&b==c)
		  return "tam giac deu";
	  else if (a==b || a==c||b==c)
		  return "tam giac can";
	  else if (a*a == b*b+c*c||b*b == a*a+c*c||c*c == a*a+b*b)
		  return "tam giac vuong";
	  else
		  return "tam giac";
	  
	
}
  
	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
//		Scanner scan = new Scanner(System.in);
//		
//		
//		double x;
//		int n;
//		System.out.print("nhap n  = ");
//		n=scan.nextInt();		
//		System.out.print("nhap x = ");
//		x = scan.nextDouble();
//		
//		System.out.println("S luy thua = "+tinhtong(n,x));
//		System.out.println("S = S1 +S2 ="+tinhS(n,x));
		
		double a , b,c;
		Scanner scan =new Scanner(System.in);
		System.out.println("a = ");
		a=scan.nextDouble();
	
		System.out.println("b = ");
		b=scan.nextDouble();
		
		System.out.println("c = ");
		c = scan.nextDouble();
		
		if (kiemtratamgiac(a,b,c))
			System.out.println(loaitamgiac(a,b,c));
		else
			System.out.println("KHONG HOP LE");
		
		
			
	
		
	}
}



```

```java
import java.math.MathContext;
import java.util.Scanner;


public class Bai71 {

	
	
		
	
  private static double tinhS(int n , double x) {
	  double  S1=1,S2=1;
	  for (int i =1;i<=n;i++)
		  S1*=(x*x+x+1);
	  for (int i =1;i<=n;i++)
		  S2*=(x*x-x+1);
	  return S1+S2;
	  
	
}
  
  private static boolean kiemtratamgiac (double a, double b, double c) {
	 if (a+b<c || a +c <b || b+c<a  )
		 return false;
	 else
		 return true;
	
}
  
  public static String loaitamgiac(double a, double b, double c) {
	  if (a==b && a==c&&b==c)
		  return "tam giac deu";
	  else if (a==b || a==c||b==c)
		  return "tam giac can";
	  else if (a*a == b*b+c*c||b*b == a*a+c*c||c*c == a*a+b*b)
		  return "tam giac vuong";
	  else
		  return "tam giac";
	  
	
}
  
  public static boolean ktsonguyento(int a) {
	 boolean ketqua=true;
	  if (a>=2){
		  for (int i=2;i<=Math.sqrt(a);i++)
				 if (a%i==0)
					 {
					 	ketqua=false;
					 	break;					 	
					 }		  	  
	  }
	  else
		  ketqua =false;
	return ketqua;
	 
	  	
	
}
  public static int tongsonguyento(int a) {
	  
	int s  = 0;
	for (int i=2;i<=a;i++)
		if (ktsonguyento(i))
			s+=i;
		
	return s;
}
  
  
	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
//		Scanner scan = new Scanner(System.in);
//		
//		
//		double x;
//		int n;
//		System.out.print("nhap n  = ");
//		n=scan.nextInt();		
//		System.out.print("nhap x = ");
//		x = scan.nextDouble();
//		
//		System.out.println("S luy thua = "+tinhtong(n,x));
//		System.out.println("S = S1 +S2 ="+tinhS(n,x));
		
//		double a , b,c;
//		Scanner scan =new Scanner(System.in);
//		System.out.println("a = ");
//		a=scan.nextDouble();
//	
//		System.out.println("b = ");
//		b=scan.nextDouble();
//		
//		System.out.println("c = ");
//		c = scan.nextDouble();
//		
//		if (kiemtratamgiac(a,b,c))
//			System.out.println(loaitamgiac(a,b,c));
//		else
//			System.out.println("KHONG HOP LE");
		System.out.println(tongsonguyento(10));
		
			
	
		
	}
}


```

```java
//kiem tra so nguyen to
public class Songuyento {
	private static boolean ktsonguyento(int n) {
		boolean kt=true;
		if (n>=2) {
			for (int i = 2; i<=Math.sqrt(n);i++)
				if (n%i==0 ) {
						kt =false;
						break;
					
				}
		}
		else {
			kt =false;
		}
		return kt;
				
		
		
	}
	
	public static void main(String[] args) {
		for (int i =1; i<=100;i++) {
			if (ktsonguyento(i)==true) {
				System.out.println("So  "+i + " "+ "la so nguyen to");
			}
			
		}
		
		
	}
}
```
```java
package thucHanh;

import java.util.Scanner;

public class DocSo {

	private static String doc1So(int so) {
		switch(so) {
		case 0:
			return "khong";
		case 1:
			return "mot";
		case 2:
			return "hai";
		case 3:
			return "ba";
		case 4:
			return "bon";
		case 5:
			return "nam";
		case 6:
			return "sau";
		case 7:
			return "bay";
		case 8:
			return "tam";
		case 9:
			return "chin";
		default:
			return "khong biet";
		}
	}
	private static String doc3So(int so) {
		int ht,hc,hd;
		//so = 123
		ht = so/100;	//1
		hc = so%100/10; //2
		hd = so%100%10;	//3
		if(ht==0)
			if(hc==0)
				return doc1So(hd);
			else
				return doc1So(hc) + " muoi "+ doc1So(hd);
		else
			return doc1So(ht) + " tram " + doc1So(hc) + " muoi "+ doc1So(hd);
	}
	
	public static void main(String[] args) {
		int so=0;
		do {
			Scanner scan = new Scanner(System.in);
			System.out.print("Nhap 1 so (0-999): ");
			try {
				so = scan.nextInt();
			}catch(Exception ex) {
				System.out.println("\tSo nhap khong hop kieu\n");
				continue;
			}
			if(so<0||so>999)
				System.out.println("\tSo nhap phai tu 0 den 9\n");
		}
		while(so<0||so>999);
		System.out.println("Chu so la: "+doc3So(so));
	}

}

```


```java

package thucHanh;

import java.util.Scanner;

public class DocSo {

	private static String doc1So(int so) {
		switch(so) {
		case 0:
			return "khong";
		case 1:
			return "mot";
		case 2:
			return "hai";
		case 3:
			return "ba";
		case 4:
			return "bon";
		case 5:
			return "nam";
		case 6:
			return "sau";
		case 7:
			return "bay";
		case 8:
			return "tam";
		case 9:
			return "chin";
		default:
			return "khong biet";
		}
	}
	public static void main(String[] args) {
		int so=0;
		do {
			Scanner scan = new Scanner(System.in);
			System.out.print("Nhap 1 so (0-9): ");
			so = scan.nextInt();
			if(so<0||so>9)
				System.out.println("\tSo nhap phai tu 0 den 9\n");
		}
		while(so<0||so>9);
		System.out.println("Chu so la: "+doc1So(so));
	}

}



```

# BUOI 9
```java
package thucHanh;

public class Vd2 {
	
	public static double cong(int a, int b) {
		return (double)a+b;
	}
	public static double tru(int a, int b) {
		return (double)a-b;
	}
	public static double nhan(int a, int b) {
		return (double)a*b;
	}
	public static double chia(int a, int b) {
		return (double)a/b;
	}
	
	public static double Tinh1(int a, int b, String phepToan) throws Exception {
		double kq = 0;
		switch(phepToan) {
		case "+":
			return cong(a,b);
		case "-":
			return tru(a,b);
		case "*":
			return nhan(a,b);
		case "/":
			return chia(a,b);
		default:
			throw new Exception("Khong biet phep toan nay");
		}
	}
	
	enum PhepToan{CONG,TRU,NHAN,CHIA};
	
	public static double Tinh2(int a, int b, PhepToan pt) throws Exception {
		double kq = 0;
		switch(pt) {
		case CONG:
			return cong(a,b);
		case TRU:
			return tru(a,b);
		case NHAN:
			return nhan(a,b);
		case CHIA:
			return chia(a,b);
		default:
			throw new Exception("Khong biet phep toan nay");
		}
	}
	
	enum PhepToan2{CONG,TRU,NHAN,CHIA;
		double Tinh(int a, int b) {
			switch (this) {
			case CONG:
				return (double)a+b;
			case TRU:
				return a-b;
			case NHAN:
				return (double)a*b;
			case CHIA:
				return (double)a/b;
			default:
				throw new AssertionError("Phep toan khong biet");
			}
		}
	};
	
	public static void main(String[] args) throws Exception {
		int a=5, b=4;
		double kq;
		kq = Tinh1(a,b,"+");
		System.out.println("ket qua = "+kq);

		kq = Tinh2(a,b,PhepToan.CONG);
		System.out.println("ket qua = "+kq);
		
		kq = PhepToan2.CONG.Tinh(a, b);
		System.out.println("ket qua = "+kq);
		
		kq = PhepToan2.CHIA.Tinh(a, b);
		System.out.println("ket qua = "+kq);

	}

}


```

# BUOI 9 - PHAN 1

```java
package thucHanh;

import java.util.Calendar;

public class Vd1 {

	enum Phai{NAM,NU};  //enumeration (liet ke) cac hang so duoc dat ten
	enum TrinhDo{PHOTHONG,CAODANG,DAIHOC,CAOHOC,TIENSI};
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String phai1;
		phai1 = "nam";
		phai1 = "nu";
		int phai2;
		phai2=1;
		phai2=2;
		boolean phai3;
		phai3=true;
		phai3=false;
		
		Phai p = Phai.NAM;
		//int TrinhDo;
		//1: pt
		//2: cd
		//3: dh
		//4: ch
		//5: ts
		TrinhDo td = TrinhDo.DAIHOC;
		
		Calendar lich = Calendar.getInstance();
		int thang = lich.get(Calendar.MONTH);
		System.out.println("thang = "+thang);
		int nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		lich.set(2018, 5, 15);
		nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		
	}

}


```

## Bai 09 - bo sung phuong thuc
```java

package thucHanh;

import java.util.Calendar;

public class Vd1 {

	enum Phai{NAM,NU};  //enumeration (liet ke) cac hang so duoc dat ten
	enum TrinhDo{PHOTHONG(1),CAODANG(2),DAIHOC(3),CAOHOC(4),TIENSI(5);
			private int giaTri;
			private TrinhDo(int gt) {
				giaTri=gt;
			}
			public int getGiaTri() {
				return giaTri;
			}
		};
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String phai1;
		phai1 = "nam";
		phai1 = "nu";
		int phai2;
		phai2=1;
		phai2=2;
		boolean phai3;
		phai3=true;
		phai3=false;
		
		Phai p = Phai.NAM;
		//int TrinhDo;
		//1: pt
		//2: cd
		//3: dh
		//4: ch
		//5: ts
		TrinhDo td = TrinhDo.DAIHOC;
		
		Calendar lich = Calendar.getInstance();
		int thang = lich.get(Calendar.MONTH);
		System.out.println("thang = "+thang);
		int nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		lich.set(2018, 5, 15);
		nct = lich.get(Calendar.DAY_OF_WEEK);
		System.out.println("ngay cua tuan = "+nct);
		
		for(TrinhDo t:TrinhDo.values())
			System.out.println(t);
	
		for(TrinhDo t:TrinhDo.values()) {
			System.out.println(t.name() + " - " + t.getGiaTri());
		}
	}

}
```


```java

package baiTap;

import java.util.Random;
import java.util.Scanner;

public class BT9_2 {

	public static void main(String[] args) {
		boolean trangThai=true;
		String chon;
		Scanner scan = new Scanner(System.in);
		do {
			System.out.print("Chon (q,s,p,t): ");
			chon = scan.nextLine();
			Random rd = new Random();
			int mayChon = rd.nextInt(3)+1; //0 1 2 -> 1 2 3
			System.out.println("May chon: "+mayChon);
			if(chon.equals("q"))
				trangThai=false;
		}while(trangThai);
	}

}


```