# Slash Command 환경설정 및 수행

## 작업순서
1. slash command 설정 (등록과정)
1. 명령(comand) 수행

![SlashCommand 작업순서](https://github.com/slack-eblee73/42slack-bot/raw/main/images/slash_command_configure.jpg)

***


## 1. slash command 설정 (등록과정)
### slack-bot 다운로드 및 실행
```sh
git clone https://github.com/innovationacademy-kr/42slack-bot
cd 42slack-bot
npm i
cp .env.sample .env
# set up .env values
open http://localhost:4002
npm start
```

### 서버외부에 노출하기 (ngrok 사용)
참조 : https://okdevtv.com/mib/ngrok
```sh
# install
npm i -g ngrok
# start 
ngrok http 4002
```

### slack app에 설정
* 관리하는 slack app으로 이동 ( https://api.slack.com/apps ) <br/>
![SlackApp으로 이동](https://github.com/slack-eblee73/42slack-bot/raw/main/images/selectSlackApp.jpg)

* app 선택 후, "Slash Commands" 메뉴로 이동<br/>
![SlashCommand 메뉴로 이동](https://github.com/slack-eblee73/42slack-bot/raw/main/images/moveSlashCommandMenu.jpg)

* 명령어 생성<br/>
Command : 사용할 명령어 ( “/”로 시작한다. )<br/>
Request URL : 요청할 주소<br/>

![Command 설정](https://github.com/slack-eblee73/42slack-bot/raw/main/images/configureSlashCommand.jpg)

***

## 2. 수행

### bot-test 선택
* 채널에 “/” 입력하면 아래와 같이 수행할 수 있는 명령어 목록이 표시됨<br/>
![Command 선택](https://github.com/slack-eblee73/42slack-bot/raw/main/images/testSlashCommand_1.jpg)

* /bot-test menu 입력<br/>
![Command 수행](https://github.com/slack-eblee73/42slack-bot/raw/main/images/testSlashCommand_2.jpg)

* 결과 출력<br/>
![Command 수행결과](https://github.com/slack-eblee73/42slack-bot/raw/main/images/testSlashCommand_3.jpg)


***
## 참고 - Bot Service 자체 테스트

### local command test
```sh
curl -X POST localhost:4002/marvin -H 'Content-Type: application/json' -d '{"text": "lotto"}'
```

### local web browser test
```sh
http://localhost:4002
```

### 외부노출 web browser test
```sh
http://****.ngrok.io
```

### Slack --> WebApp 보낼 때 주요 항목
* token : App --> Basic Information --> App Credentials --> Verification Token
* text  : 보낸 명령어들 ( menu | secret | ...)

```sh
token=...
text=menu....
team_id=...
team_domain=...
channel_id=...
channel_name=...
user_id=....
user_name=...
command=....
api_app_id=....
is_enterprise_install=...
response_url=...
trigger_id=....
```

