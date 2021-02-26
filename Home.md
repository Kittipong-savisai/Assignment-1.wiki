welcome to the Assignment-1  
นาย กิตติพงษ์ สาวิสัย 613020983-9 SECTION 2 
คำอธิบายขั้นตอนที่ดำเนินการไปทั้งหมด (Step-by-step)

-แนวทางการติดตั้ง jenkins


![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/begins.JPG)


-ทำการ install java 8 
![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/1.JPG)


-ทำการ Edit หรือ เพิ่มค่า java8 ใน Environment variables

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/2.JPG)


-ค้นหาและดาวน์โหลด jenkins

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/3.JPG)

-ลงโปรแกรท jenkins ทำการใส่รหัสตามที่ไฟล์ต้องการ

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/4.JPG)
![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/5.JPG)

-ระบบทำการ getting Starter เพอ่มติดตั้งฟังก์ชั่นพร้อมใช้งาน

![ติดตั้งไฟล์ชั่นต่างๆ ทำการรอผลการทำงาน](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/6.JPG)
![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/7.JPG)

-ทำการ register login ใส่ชื่อ user ฯลฯ

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/8.JPG)

-โปรแกรมจะให้ทางเลือกในการรันโปรแกรม jenkins ผ่านทางเว็บไซต์ http://localhost:8080/ แล้วทำงานได้ผ่าน Url นั้น

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/9.JPG)

-โปรแกรมพร้อมทำงาน

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/10.JPG)

-หน้า Dashboard ของโปรแกรม jenkins

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/11.JPG)

-ทำการ Configure ระบบ

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/12.JPG)

**Jenkins สามารถ Pull code จาก GitHub ได้**
-สร้าง New item ตั้งชื่อและ เลือก Freestyle Project

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/13%20git.JPG)

-นำลิงค์ที่อยู่ของ Git Hub ที่ต้องการมาใส่

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/14%20g.JPG)

-ใส่ที่อยู่ของ Git Hub ลงไปใน Source code management เลือก Git

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/15g.JPG)

-กลับมาที่ Dashboard แล้วทำการ build now 

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/16%20buidnow.JPG)

-ดูผลการ Build แล้วทำการตรวจสอบ Console Output 

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/17%20output.JPG) 



**Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ**

-สาธิตการสร้างโปรเจค ชื่อ python application เลือกการทำงานแบบ Pipeline

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/18%20py.JPG)

-ใส่คำอธิบายใน Description 

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/19%20py.JPG)


-เลือก Pipeline แบบฟังก์ชั่น Pipeline script from SCM

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/20py.JPG)

-Jenkins สามารถ Compile code ได้

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/21py.JPG)

*Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้*

-สาธิตการใช้งาน เลือก new item (Freestyle project)

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/22%20ro.JPG)


-เลือก build ที่ทำการ Execute Windows batch command ได้ เพื่อให้ทำการ batch command

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/23%20ro.JPG)

-นำที่อยู่ของ Project Robot มาใส่เพื่อทำการ Execute Windows batch command

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/25%20ro.JPG)

-เมื่อทำการสร้าง Project Robot ทำการ build now พร้อมตรวจสอบ Console output

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/25%20ro.JPG)

**-ติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้**

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/26.JPG)

![](https://github.com/Kittipong-savisai/Assignment-1/blob/main/image_jenkins/27.JPG)