[日本語](#日本語) | [English](#english)

## 日本語

## スキルゼミWebゲーム開発
### 計算ゲーム

#### 実行方法(ローカルホスト)
* ドッカーを立ち上げる．  
  $ docker-compose up -d
* ブラウザで，ポート番号5001にアクセスする．  
  http://localhost:5001

#### ゲームの開始方法(ローカルホスト)
* 参加者
  ポート番号5001にアクセスし，名前を入力しゲーム開始をクリックし，待機する．  
  http://localhost:5001

* ホスト
  スーパーユーザーのurlにアクセスする．参加者が集まったら，「ゲーム開始」をクリック．  
  http://localhost:5001/superuser

  注意：連続でゲームを行うときは，「DBの削除」，「ゲームが始まらないように設定」をクリックする．

---

## English

### Skill Seminar Web Game Project
### Math Game

> Category: team project in the skill seminar at my university lab

#### How to run (localhost)
* Start Docker.  
  `$ docker-compose up -d`
* Open port 5001 in your browser.  
  http://localhost:5001

#### How to start a game (localhost)
* Players  
  Open port 5001, enter your name, click the start button and wait.  
  http://localhost:5001

* Host  
  Open the superuser URL. Once all players have joined, click "ゲーム開始" (Start game).  
  http://localhost:5001/superuser

  Note: to play several games in a row, click "DBの削除" (Delete DB) and "ゲームが始まらないように設定" (Prevent the game from starting).
