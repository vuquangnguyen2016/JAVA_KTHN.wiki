## Buoi 1 - JAVA - Introduction
1. Moi truong phat trien
  * Cai Eclipse
  * Cai JDK va JRE
2. ### Bat dau Project

 1. *Nhắc lệnh* Ctrl+M -> Gõ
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
 

 


