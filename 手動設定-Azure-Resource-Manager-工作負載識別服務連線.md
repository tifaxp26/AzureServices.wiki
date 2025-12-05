[[_TOC_]]

# 說明
組織A 要使用 組織B 的 Azure服務

## 組織B 訂閱帳戶 授權 
角色: 參與者
<img width="1246" height="399" alt="image" src="https://github.com/user-attachments/assets/1ac03a7f-d62b-40c4-9ed0-194200da52c2" />

在 Portal 切換目錄
<img width="1254" height="610" alt="image" src="https://github.com/user-attachments/assets/f78b4056-91a8-4b22-8183-db855e872af8" />

檢查 目的端服務 訂閱帳戶
<img width="1253" height="399" alt="image" src="https://github.com/user-attachments/assets/f7488f64-cbe2-4ac5-9ace-4ad3ebb45615" />

檢查 目的端服務 ACR
<img width="1254" height="399" alt="image" src="https://github.com/user-attachments/assets/6cbd8a5c-c840-427c-b0d9-0d15a62452fd" />

## 進到 Azure DevOps
1. 進到 專案設定
進到 Service Connections 功能
建立 新 Service Connections，選 Azure Reource Manager
<img width="1234" height="543" alt="image" src="https://github.com/user-attachments/assets/b63b1f50-6786-4844-a81e-b4406d63b5d9" />
<img width="562" height="443" alt="image" src="https://github.com/user-attachments/assets/c569728b-5180-4d5f-94bb-353f7037810b" />

2. Identity type: 要選 手動設定
Credential: 要選 Workload identity federation  (同盟認證)
系統、服務會自動更新 密碼
<img width="481" height="569" alt="image" src="https://github.com/user-attachments/assets/340c6be9-85e2-4302-bb1e-1c1214e91092" />

3. Environment: 選 Azure Cloud
Server Url: 預設 
Scope Level: 選 Subscription
Subscription ID: 輸入 組織B 的訂閱帳戶 ID
Subscription Name: 輸入 組織B 的訂閱帳戶 Name
<img width="481" height="569" alt="image" src="https://github.com/user-attachments/assets/62c0f565-0e8c-473a-b930-0937b08fdd8d" />

4. Authentication 
我們使用 應用程式註冊 的方式，進行授權
Applcation (client) ID: 輸入 組織B 提供的 應用程式註冊 Client_ID
Directory (tenant) ID: 輸入 組織B 提供的 組織_ID
ARM 服務 會自動產生 
Issuer 及 Subject identifier 要將此資訊提供給 組織B 進行設定
<img width="495" height="880" alt="image" src="https://github.com/user-attachments/assets/9955842d-5f25-4eb1-b117-fffb162e399d" />

5. 組織B 進到 Azure 應用程式註冊
進行同盟認證
![顯示 [同盟認證] 索引卷標的螢幕快照。](https://learn.microsoft.com/zh-tw/azure/devops/pipelines/release/approvals/media/federated-credentials-choice.png?view=azure-devops)

![顯示選取同盟認證案例的螢幕快照。](https://learn.microsoft.com/zh-tw/azure/devops/pipelines/release/approvals/media/federated-credential-scenario.png?view=azure-devops)

![Azure DevOps 和 Azure 入口網站 中同盟認證的比較螢幕快照。](https://learn.microsoft.com/zh-tw/azure/devops/pipelines/release/approvals/media/copy-federated-credential.png?view=azure-devops)

6. 建立完畢
<img width="941" height="814" alt="image" src="https://github.com/user-attachments/assets/98a0e2ba-5128-4846-895b-95f39e9633a9" />

7. 到 Pipelines > Release 
資料來源 選 Azure Container Registy，
要能選到 ARM Service Connection
<img width="1922" height="921" alt="image" src="https://github.com/user-attachments/assets/8f567cf7-814d-4480-a7b5-4253b3177dbb" />


# 參考
https://learn.microsoft.com/zh-tw/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops&tabs=app-registration