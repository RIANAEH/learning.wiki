
SonarQube 서버를 실행시킵니다. 
```shell
nohup java -jar lib/sonar-application-8.9.9.56886.jar &
```

Jenkins 프로젝트와 SonarQube 연동이 완료되면 빌드에 SonarQube 아이콘이 표시되는 것을 확인 할 수 있습니다. 
<img width="302" alt="image" src="https://user-images.githubusercontent.com/45311765/184083917-573c0510-4a4c-4126-9621-129a90d9cd7c.png">

## 플러그인 설치하기
저는 8.9.9 버전의 SonarQube를 사용하고 있으므로 1.8.2 버전으로 다운 받았습니다. 
```shell
wget https://github.com/mc1arke/sonarqube-community-branch-plugin/releases/download/1.8.2/sonarqube-community-branch-plugin-1.8.2.jar
```
다운 받은 jar 파일을 사용하는 SonarQube의 extensions/plugin 폴더로 넣어주면 플러그인이 설치됩니다.
```shell
mv sonarqube-community-branch-plugin-1.8.2.jar sonarqube-8.9.9.56886/extensions/plugins/
```
`config/sonar.properties`파일 하단에 다음 설정을 추가해줍니다. 
```shell
# EXTERNAL PLUGIN
sonar.web.javaAdditionalOpts=-javaagent:./extensions/plugins/sonarqube-community-branch-plugin-1.8.2.jar=web
sonar.ce.javaAdditionalOpts=-javaagent:./extensions/plugins/sonarqube-community-branch-plugin-1.8.2.jar=ce
```
SonarQube 서버를 재시작 후 사이트에 접속하면 외부 플러그인을 사용하는 것에 대한 위험사항을 알려주지만 저희는 그냥 쓰렵니다. 
<img width="520" alt="image" src="https://user-images.githubusercontent.com/45311765/184089358-2c0becad-1269-4789-aed1-fc68007bc2b1.png">

Administration > Marketplace에서 [Community Branch Plugin](https://github.com/mc1arke/sonarqube-community-branch-plugin)이 보이면 정상적으로 설치 된 것입니다. 
<img width="1108" alt="image" src="https://user-images.githubusercontent.com/45311765/184089779-e270f245-9878-4840-9f63-df00f2896489.png">

## Github 앱 생성하기

<img width="886" alt="image" src="https://user-images.githubusercontent.com/45311765/184090749-7713b82f-d9e5-4c18-a374-9e2850e38437.png">

<img width="716" alt="image" src="https://user-images.githubusercontent.com/45311765/184092538-bcb17c55-ce69-4adf-96ef-26f36f7af2d0.png">

<img width="604" alt="image" src="https://user-images.githubusercontent.com/45311765/184094831-4afb88d5-52a0-419e-aeca-8595111ab011.png">

<img width="1235" alt="image" src="https://user-images.githubusercontent.com/45311765/184095147-229b4a6a-59b1-4ef1-9597-bedbd4b1e7ff.png">

<img width="1116" alt="image" src="https://user-images.githubusercontent.com/45311765/184108628-26c5112c-d3e0-413c-98b8-ee2ff7972431.png">


- https://mangkyu.tistory.com/229
- https://docs.sonarqube.org/8.5/analysis/pr-decoration/

## 참고 자료
- https://seller-lee.github.io/static-code-analysis-part3
- https://yeonyeon.tistory.com/83?category=931428