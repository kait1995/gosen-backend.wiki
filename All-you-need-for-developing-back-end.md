1. JDK 17  
https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html

2. Spring Tools  
https://spring.io/tools  
![image](https://github.com/kait1995/gosen-backend/assets/136952326/9d60db27-6c76-447b-a425-14858a22bb44)

3. STS4起動  
`./SpringToolSuite4 -clean`  
![image](https://github.com/kait1995/gosen-backend/assets/136952326/12870302-e9b6-41bd-9259-4db88450eff4)


4. Eclipse Enterprise Java and Web Developer Toolsをインストール  
Help > EclipseMarketplace   
![image](https://github.com/kait1995/gosen-backend/assets/136952326/28bbd644-4c33-4dbe-96ad-3981089c7a09)  

5. JDKを設定  
![image](https://github.com/kait1995/gosen-backend/assets/136952326/a3c3074e-418b-48b1-9bed-30c3b0cd5693)

![image](https://github.com/kait1995/gosen-backend/assets/136952326/762ac76c-34f6-4c7e-9389-13387f0325fe)

6. Lombok のインストール   
「ダウンロードしてインストール」か「mavenを使う」方法を選べます。

・ダウンロードしてインストール
https://projectlombok.org/downloads/lombok-1.18.16.jar  
ダウンロードしたらダブルクリックで起動。  
![image](https://github.com/kait1995/gosen-backend/assets/136952326/fc17c193-4509-4b51-963e-10285855109e)  
specify locationをクリックしてSTSを展開したフォルダを選択してOK  
![image](https://github.com/kait1995/gosen-backend/assets/136952326/3f4efa84-4ceb-4cea-bc0d-a3fbed4a304d)  

・mavenを使う  
pom.xmlファイルに下記を追加する。  
```
<dependency>
	<groupId>org.projectlombok</groupId>
	<artifactId>lombok</artifactId>
	<version>1.18.28</version>
	<scope>provided</scope>
</dependency>
```
![image](https://github.com/kait1995/gosen-backend/assets/136952326/439d8659-496e-4348-8983-954c077bd9dd)

追記したら、maven updateを実行。  
プロジェクトを右クリック->maven->update project


7. H2 console  
application.propertiesに下記を追加する。
```
spring.jpa.show-sql=true  
spring.datasource.url=jdbc:h2:mem:testdb  
```