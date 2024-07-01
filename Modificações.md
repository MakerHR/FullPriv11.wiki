### Serviços que são desativados

    "DiagTrack", #serviço coleta dados de diagnóstico e uso
    "WbioSrvc", #Desativa o serviço de biometria
    "dmwappushservice", #Device Management Wireless Application Protocol (WAP) Push message Routing Service
    "WMPNetworkSvc", #Windows Media Player Network Sharing Service
    "RemoteRegistry", #Registro remoto
    "RetailDemo", #Usado para demonstrações de varejo e não é necessário para usuários finais
    "SysMain", #Superfetch serve para preenche a RAM do sistema com dados frequentemente usados, desativar para economizar recursos e privacidade.
    "OneSyncSvc", #Sincroniza emails, contatos, calendários e outras informações do usuário.
    "lfsvc", #Permite que aplicativos usem a sua localização.
    "WerSvc" #Serviço de Relatórios de Erro do Windows

### Registros que são modificados no processo

`#Desativar a Telemetria:`
![6714ae9a795aa2bed5464d8b595a34bc](https://github.com/MakerHR/FullPriv11/assets/6971264/91ec7f48-61b2-4307-8d3f-d175724bd148)
![6714ae9a795aa2bed5464d8b595a34bc](https://github.com/MakerHR/FullPriv11/assets/6971264/05beafa3-1003-4d0a-89ec-323b91afecd7)

 `"HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -Value 0 `

`#Desativar o ID de Publicidade:`
 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo" -Name "Enabled" -Value 0`

`#Desativar Sugestões na Tela de Bloqueio:`
 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager" -Name "SubscribedContent-338389Enabled" -Value 0`
`#Desativar Sugestões do Cortana:`

 `"HKCU:\Software\Microsoft\Personalization\Settings" -Name "AcceptedPrivacyPolicy" -Value 0`
`#Desativar o Rastreamento de Atividade:`

 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches\Activity History" -Name "StateFlags0001" -Value 0`
`#Desativar a Localização:`

 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location" -Name "Value" -Value "Deny"`
`#Desativar Diagnóstico de Erros:`

 `"HKCU:\Software\Microsoft\Windows\Windows Error Reporting" -Name "Disabled" -Value 1`
`#Desativar Atualizações Peer-to-Peer (P2P):`

 `"HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\DeliveryOptimization\Config" -Name "DODownloadMode" -Value 0`
`#Desativar a Personalização de Entrada:`

 `"HKCU:\Software\Microsoft\InputPersonalization" -Name "RestrictImplicitTextCollection" -Value 1`
 `"HKCU:\Software\Microsoft\InputPersonalization" -Name "RestrictImplicitInkCollection" -Value 1`

`#Desativar a Sincronização de Configurações:`
 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\SettingSync" -Name "SyncSettings" -Value 2`

`#Desativa histórico de area de transferência`
 `"HKCU:\Software\Microsoft\Clipboard" -Name "EnableClipboardHistory" -Value 0 -Type DWord`

`#Personalização de tinta e digitação`
 `"HKCU:\Software\Microsoft\InputPersonalization\TrainedDataStore" -Name "HarvestContacts" -Value 0 `

`#Experiências personalizadas com dados de diagnóstico para usuário atual`
 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\Privacy" -Name "TailoredExperiencesWithDiagnosticDataEnabled" -Value 0 `

`#Melhore o reconhecimento de tinta e digitação`
 `"HKCU:\Software\Microsoft\Input\TIPC" -Name "Enabled" -Value 0 `

`#Online Speech Recognition`
 `"HKCU:\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy" -Name "HasAccepted" -Value 0 `

`#Desativar Permitir que o Windows melhore os resultados de inicialização e pesquisa rastreando lançamentos de aplicativos`
 `"HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" -Name "Start_TrackProgs" -Value 0 `