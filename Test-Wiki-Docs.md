### **Module search Form**

|   | **TP Ref** | **Confirm  point** | **View Point** | **Test purpose** | **Condition** | **Step** | **Expected Result** | **Test Result** | **Note** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   | **TP Ref** | **Confirm  point** | **View Point** | **Test purpose** | **Condition** | **Step** | **Expected Result** | **Test Result** | **Note** |
| **1** | 1.1.1 | Screen Display | Item | Number of item |   |
1. Accesss  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
 | Have 121 item:
- Label Title
- Label show mesage area
- Label Regtime
- Text Field Redtime
- Label User
- Text Field User
- Label Label CP\_ID
- Text Field CP\_ID
- Label YID
- Text Field YID
- Button Search
- Table Search Result
 |   |   |
| **2** | 1.1.5 |   | Design | Layout |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search screen form
 | Layout is not broken.Alignment is correctly.Background is corectlyLayout between section displayed properly. |   |   |
| **3** | 1.1.5 |   |   | Message area |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search screen form
 |

 |   |   |
| **4** | 1.1.5 |   |   | Label RegtimeLB UserLB CP\_IDLB YID |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check Label Regtime, LB User, LB CP\_ID, LB YID
 |

 |   |   |
| **5** | 1.1.5 |   |   | TF RegtimeTFUserTF CP\_IDTF YID |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check TF Regtime, TF User, TF CP\_ID, TF YID
 |

 |   |   |
| **6** | 1.1.5 |   |   | Button search |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check Button search
 |

 |   |   |
| **7** | 1.1.7 |   | Translation | Button search |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check Button search
 | ログイン |   |   |
| **8** | 1.1.7 |   |   | Label Regtime |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check Regtime label
 | 作業月 |   |   |
| **9** | 1.1.7 |   |   | Label User |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check User label
 | 作業者 |   |   |
| **10** | 1.1.7 |   |   | Label CP\_ID |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check CP\_ID label
 | キャンペーンID |   |   |
| **11** | 1.1.10 |   |   | Date |   |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Check search form
3. Check format date
 | YYYY-MM |   |   |
| **12** | 1.1.16 |   | Browser Compatibility | Chrome |   |
1. Open Chrome
2. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
3. Check search form
 | Layout is not broken. |   |   |
| **13** | 2.4.1 |   | Screen transition | search Success | Input valid username &amp; password |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input &#39;vtin&#39; into username
3. Input &#39;abc123&#39; into password
4. Click button search
 | Go to search success page |   |   |
| **14** | 7 |   |   | search Fail | Input invalid username |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input &#39;vtin123&#39; into username
3. Input &#39;abc123&#39; into password
4. Click button search
 | Show error message
&quot;パスワードを入力してください。&quot;  |   |   |
| **15** | 7 |   |   | search Fail | Input invalid password |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input &#39;vtin123&#39; into username
3. Input &#39;123456&#39; into password
4. Click button search
 | Show error message
 &quot;パスワードを入力してください。&quot;  |   |   |
| **16** | 8 | Input check | Compulsory check | Username text box | Not input |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Don&#39;t Input on username:
3. Click button search
 | Show error message&quot;アカウントもしくはメールアドレスを入力してください&quot; |   |   |
| **17** | 8 |   |   | Username text box | Input |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input &#39;vtin&#39; into username
3. Click button search
 | Not show error message |   |   |
| **18** | 8 |   |   | Password text box | Not input |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input &#39;vtin123&#39; into username
3. Don&#39;t type on password
4. Click button search
 | Not show error message.Reload pageShow error message&quot;アカウントもしくはメールアドレスを入力してください&quot; |   |   |
| **19** | 9 | DB connection failure |   |   |   |   |   |   |   |
| **20** | 10 | Input | Long text | Username text box | Input long text |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input long text into username
 | Layout is not broken. |   |   |
| **21** | 10 |   |   | Password text box | Input long text |
1. Access  [https://bouncer.corp.yahoo.co.jp/search-screen/](https://bouncer.corp.yahoo.co.jp/login/)
2. Input long text into password
 | Layout is not broken. |   |   |