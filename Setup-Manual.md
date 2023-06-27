
## 1. 必要なツール一覧

・JDK 17  
https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html

・Spring Tool Suite (STS)  
https://spring.io/tools  

## 2. インストール方法および設定方法  
### 2.1 JDKのインストール方法  
https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/windows-7-install.html

### 2.2 STS起動方法  
ダウンロードした「Spring Tools 4 for Eclipse」を展開します。  
その中に「SpringToolSuite4」があるので、下記の方法で起動してください。
1. ダブルクリック  
2. ファイルのある階層でコマンドを実行して起動  
`./SpringToolSuite4 -clean`  

### 2.3 STSにJDKを設定する方法  
下記のリンクも参考にしてください。  
https://www.baeldung.com/maven-eclipse-jdk-configuration#jdk-configuration

![image](https://github.com/kait1995/gosen-backend/assets/136952326/a3c3074e-418b-48b1-9bed-30c3b0cd5693)
![image](https://github.com/kait1995/gosen-backend/assets/136952326/762ac76c-34f6-4c7e-9389-13387f0325fe)

### 2.4 Gitを使用した作業の準備とプロジェクトのインポート 
まず、下記の順番でクリックしてください。Viewが表示されます。  
Window -> Show View -> Other... -> Git -> Git Staging   
![image](https://github.com/kait1995/gosen-backend/assets/25243356/d0b56e95-464e-4d0b-9974-3f845bdaf838)

次に、左領域の「Package Explorer」で右クリックしてください。  
下記の手順のとおりに進めてください。  
import... -> Git -> Projects from Git  
![image](https://github.com/kait1995/gosen-backend/assets/25243356/bb7e136e-c146-4ba0-8de5-0b2f9825bdf2)

次に、Clone URIをクリックしてください。  
![image](https://github.com/kait1995/gosen-backend/assets/25243356/0db53a1f-234e-4cc7-9242-f3738fc3e161)

必要な項目を全て埋めるとクローンできます。  

### 2.5 Lombokを設定  
Maven Dependenciesを開く。  
![image](https://github.com/kait1995/gosen-backend/assets/25243356/750136f2-2ac4-44d8-9118-90c77a230395)

Lombokが見つかる。  
![image](https://github.com/kait1995/gosen-backend/assets/25243356/1da10e31-7aa7-48be-9ff1-a5f8fb788fa5)

lombokがある階層に移動して、下記のコマンドを実行する。  
```
cd ~/.m2/repository/org/projectlombok/lombok/1.18.28
java -jar ./lombok-1.18.28.jar
```

![image](https://github.com/kait1995/gosen-backend/assets/25243356/16353918-8fc4-4362-aa98-8508324e9853)

「specify location」でSTSの場所を指定する。  
![image](https://github.com/kait1995/gosen-backend/assets/25243356/0c1333d0-e941-4bfb-83b1-5120f2a2f680)

最後に、「Install / Update」を実行。  
 
### 2.6 Spring Bootアプリケーションの起動方法  
左領域の「Package Explorer」にある「〜Application.java」を右クリックします。  
その後、「Run As」->「Spring Boot App」の順番でクリックすることで起動できます。    
![image](https://github.com/kait1995/gosen-backend/assets/25243356/23b5eaa8-2665-4634-be27-04e926991833)

## 3. H2 Consoleの開き方  
ブラウザで下記を開く。  
http://localhost:8080/h2-console/login.jsp

![image](https://github.com/kait1995/gosen-backend/assets/25243356/c43b25f9-9da4-4849-aaa1-df249619b0d6)


「JDBC URL」は、下記階層のspring.datasource.urlに記載されている。  
```/gosen-backend/src/main/resources/application.properties```