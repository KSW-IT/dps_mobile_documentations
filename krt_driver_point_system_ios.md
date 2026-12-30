# KRT Drivers Point System (DPS )

# KRTドライバーズポイントシステム (DPS )

© L3 Solution Co., Ltd. 2026

---

## Description / 説明

DPS (Drivers Point System) is a mobile application that allows drivers to request point withdrawals. The app provides various features to enhance the user experience and streamline the point management process.

DPS（ドライバーズ・ポイント・システム）は、ドライバーがポイントの出金を申請できるモバイルアプリケーションです。このアプリは、ユーザー体験を向上させ、ポイント管理のプロセスを効率化するためのさまざまな機能を提供しています。


---

## Version History / バージョン履歴

- `1.3.3` (current stable version / 現在の安定バージョン)

---

## Installation / インストール

**Link to install the app / アプリをインストールするためのリンク:**
iOS
[https://apps.apple.com/app/driver-point-system/id6758337382](https://apps.apple.com/app/driver-point-system/id6758337382)

Android:
[http://153.122.194.56/files/flutter_dps_apks/flutter_dps_v1_3_3.apk](http://153.122.194.56/files/flutter_dps_apks/flutter_dps_v1_3_3.apk)


---

## Notes / ノート

- For the first time, there will be no driver. So the admin or the branch manager should create a driver by using the web portal ([http://153.122.194.56/](http://153.122.194.56/)).
- 初回はドライバーが不在となります。したがって、管理者または支店長は Web ポータル ([http://153.122.194.56/](http://153.122.194.56/)) を使用してドライバーを作成する必要があります。

- Or use a Test User / またはテストユーザーを使用します:
  - **Username / ユーザー名:** huidromddev@gmail.com
  - **Password / パスワード:** Darshan1#

---

## Major Screens / 主な画面

### 1. Login Screen / ログイン画面

<img src="images/dps_flutter_login.png" width="280" alt="Login Screen"/>

- Enter the correct username (registered email ID) and password (e.g., Username: `huidromddev@gmail.com`, Password: `Darshan1#`) to log in to the app. When login is successful, it will land on the Dashboard page.
- 登録したメールIDとパスワードを正しいユーザー名（例：ユーザー名: `huidromddev@gmail.com`、パスワード: `Darshan1#`）を入力してアプリにログインしてください。成功すると、ダッシュボード ページが表示されます。

- The language of the app can be changed from the **"Select Language"** dropdown at the top right.
- アプリの言語は右上の「言語を選択する」ドロップダウンから変更できます。





#### a) Language Change Dropdown / 言語変更ドロップダウン

<img src="images/dps_flutter_langauge_dialog.png" width="280" alt="Login Screen - Language Dropdown"/>

- Press the language button in the top right corner of the Login screen to display the language dialog.
- ログイン画面右上の言語ボタンを押すと言語ダイアログが表示されます。

- The language can be changed to either English or Japanese.
- 言語は英語または日本語に変更可能です。



### 2. Dashboard Screen / ダッシュボード画面

<img src="images/dps_flutter_dashboard.png" width="280" alt="Dashboard Screen"/>

- Shows earning/reward points, balance, and recent withdrawals.
- 獲得/特典ポイント、残高、最近の出金を表示します。

#### Point Withdraw Dialog / ポイント引き出しダイアログ

<img src="images/dps_flutter_point_request.png" width="280" alt="Point Withdraw Dialog"/>

- Press the **Withdraw points** button on the Dashboard page.
- ダッシュボード ページにある「ポイントを引き出す」ボタンを押します。

- In the Point Withdraw dialog, use the **−500** and **+500** buttons to set the amount, then press **Withdraw**. The amount cannot be typed in.
- ポイント引き出しダイアログでは、「−500」「+500」ボタンでポイント数を指定し、「申請」ボタンを押します。ポイント数を直接入力することはできません。

---

### 3. Notification Screen / 通知画面

<img src="images/dps_flutter_notification.png" width="280" alt="Notification Screen"/>

- Shows notifications like general notifications, reward credit messages, etc.
- 一般通知、特典クレジットメッセージなどの通知を表示します。


---

### 4. Profile Screen / プロフィール画面

<img src="images/dps_flutter_profile.png" width="280" alt="Profile Screen"/>

- Shows details of the driver profile such as name, email, furigana, family name, and first name.
- 名前、電子メール、フリガナ、姓などのドライバーのプロフィールの詳細を表示します。

---

### 5. History / Transaction Screen / 履歴・取引画面

<img src="images/dps_flutter_transaction_1.png" width="280" 
alt="History / Transaction Screen"/>



<img src="images/dps_flutter_transaction_2.png" width="280" alt="History / Transaction Screen"/>

- Shows details such as earnings, withdrawals, financial year, balances, etc.
- 収入、出金、会計年度、残高などの詳細を表示します。

- Shows transaction details. Transactions can be reward/withdraw type.
- 取引内容を表示します。取引は報酬/出金が可能です。

- 🟢 **Green down arrow** indicates a reward/credit point transaction.
- 緑色の下矢印は特典/クレジットポイント取引を示します。

- 🔴 **Red up arrow** indicates a withdraw/debit point transaction.
- 赤い上矢印は出金・引き落としポイント取引を示します。

**Transaction Status / トランザクションのステータス:**

| Status | Color | ステータス | 色 |
|--------|-------|-----------|-----|
| Pending | 🟡 Yellow | 保留中 | 黄色 |
| Accepted | 🟢 Green | 承認済み | 緑色 |
| Rejected | 🔴 Red | 却下されました | 赤色 |
| Modified | 🔵 Blue | 修正済み | 青色 |


#### Delete Pending Withdrawal / 保留中の出金を削除

<img src="images/dps_flutter_point_cancel.png" width="280" alt="Delete Pending Transaction"/>

- A pending withdrawal transaction can be deleted from the app by clicking the delete button as shown in the figure.
- 出金トランザクションの保留ステータスは、図に示すように削除ボタンをクリックしてアプリから削除できます。

---

### 6. Settings / 設定

<img src="images/dps_flutter_setting.png" width="280" alt="Settings Screen"/>


- Change language by pressing **"Select Language"**.
- 「言語を選択する」を押すと言語を変更できます。

- Log out of the app by pressing **"Logout"**. Once logged out, the app will clear login credential data.
- 「ログアウト」を押すとアプリからログアウトできます。ログアウトすると、アプリはログイン資格情報データを消去します。

- Check version and version history by pressing **"Version: 1.3.3"**.
- 「バージョン: 1.3.3」を押すとバージョンとバージョン履歴が確認できます。

#### Version History Dialog / バージョン履歴ダイアログ

<img src="images/image4.png" width="280" alt="Version History"/>

---



## Contact / 接触

If you have any questions or inquiries regarding DPS, please contact our support team at:
**[l3solutionjapan@gmail.com](mailto:l3solutionjapan@gmail.com)**

DPS に関するご質問やお問い合わせは、サポートチーム ([l3solutionjapan@gmail.com](mailto:l3solutionjapan@gmail.com)) までお問い合わせください。

---

© L3 Solution Co., Ltd. 2026