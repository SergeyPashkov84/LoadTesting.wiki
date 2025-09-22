Мы провели НТ одновременно 1000 пользователей выполняют авторизацию - при НТ на авторизации стояла точка рандеву 1000 пользователями
Обнаружили что время отклика авторизации растёт и превышает 1,2 мин:

<img width="569" height="306" alt="image" src="https://github.com/user-attachments/assets/5b5919fb-e1e3-490c-8d70-58463d90c396" />

Смотрим нашу схему архитектуры:

<img width="680" height="421" alt="image" src="https://github.com/user-attachments/assets/6c2394b4-f34c-44a2-b76c-f676f9986212" />

Смотрим количество запросов отправляемых в CRM при авторизации:

<img width="1280" height="383" alt="image" src="https://github.com/user-attachments/assets/86ac937e-577a-42b5-9e5a-039d12c82dfb" />

Видим что на каждый запрос авторизации фронт отправляет 2 post и 7 get запросов к CRM

Смотрим эти 2 Post запроса:
`POST /CustomerOfficeService/Identity/AdvancedPhoneEmailLogin {
  "parameter": {
    "PhoneOrEmail": "**999@mymail.ru**",
    "PartnerId": "**f38c59bc-c801-ee11-b344-d6ac6ef479d9**",
    "SessionId": null
  }
}

POST /CustomerOfficeService/Contact/Update {
  "parameter": {
    "Entity": {
      "Id": "**dfa12c15-f592-f011-b349-f291f257b7d5**",
      "ContactIntId": null,
      "LastName": null,
      "Login": "**999@mymail.ru**",
      "FirstName": null,
      "MiddleName": null,
      "FullName": null,
      "GenderCode": 2,
      "BirthDate": null,
      "FamilyStatusCode": null,
      "HasChildrenCode": null,
      "EmailAddress": "**999@mymail.ru**",
      "MobilePhone": null,
      "AllowEmail": true,
      "AllowSms": true,
      "AllowPhone": false,
      "Balance": 0.0,
      "ActiveBalance": 0.0,
      "Debet": 0.0,
      "Credit": 0.0,
      "Summ": 0.0,
      "SummDiscounted": 0.0,
      "Source": 0,
      "DiscountSumm": 0.0,
      "Quantity": 0,
      "RegistrationDate": null,
      "PartnerId": null,
      "PartnerName": null,
      "OrgUnitId": null,
      "OrgUnitName": null,
      "PreferredOrgUnitId": null,
      "PreferredOrgUnitName": null,
      "MobilePhoneVerified": false,
      "EmailVerified": false,
      "CommunicationMethod": null,
      "AllowNotification": false,
      "DefaultCardId": null,
      "DefaultCardNumber": null,
      "CodeWord": null,
      "StateId": null,
      "StateName": null,
      "CityId": null,
      "CityName": null,
      "Street": null,
      "Building": null,
      "RequestedForUpdateEmailAddress": null,
      "AgreeToTerms": true,
      "LevelId": null,
      "LevelName": null,
      "LevelExternalId": null,
      "ContactType": null,
      "Citizenship": null,
      "PassportSeries": null,
      "PassportNumber": null,
      "BirthPlace": null,
      "DocumentType": null,
      "PassportUnitCode": null,
      "PassportIssuedBy": null,
      "PassportIssuedOn": null,
      "IsAddress2EqualsAddress1": null,
      "Address1PostalCode": null,
      "Address1Country": null,
      "Address1Region": null,
      "Address1City": null,
      "Address1Line1": null,
      "Address1Line2": null,
      "Address1Line3": null,
      "Address1Flat": null,
      "Address2PostalCode": null,
      "Address2Country": null,
      "Address2Region": null,
      "Address2City": null,
      "Address2Line1": null,
      "Address2Line2": null,
      "Address2Line3": null,
      "Address2Flat": null,
      "WebSiteUrl": null,
      "EducationCode": 0,
      "WorkPlace": null,
      "CriminalLiability": null,
      "CriminalArticle": null,
      "EnglishLanguage": 0,
      "FrenchLanguage": 0,
      "SpanishLanguage": 0,
      "OtherLanguage": null,
      "LeadSource": 0,
      "Snils": null,
      "AccountId": null,
      "Validity": null,
      "ExternalId": null,
      "EmailAddress2": null,
      "Flat": null,
      "Floor": null,
      "Token": null,
      "VirtualCardNumber": null,
      "StatusBalance": 0.0,
      "StatusActiveBalance": 0.0,
      "StatusDebet": 0.0,
      "StatusCredit": 0.0,
      "AllowReceiveChequeByEmail": null,
      "IsWallet": null,
      "WalletBindDate": null,
      "WalletUnbindDate": null,
      "Nfc": null,
      "ImageUrl": null,
      "StateCode": null,
      "StatusCode": null,
      "ActiveCardQuantity": null,
      "LimitPcvElected": null,
      "AmountPcvElected": null,
      "CountryName": null,
      "ModifiedOn": null,
      "ParticipantStatus": null,
      "VirtualCardId": null
    },
    "SessionId": "**6d675b96-8413-4b0b-9389-aaf63c0b4ed7**"
  }
}

Видим что динамических параметров не так много.

КРАТКОСРОЧНОЕ РЕШЕНИЕ:
Выставить таймер на обрезку длительных запросов, идущих к CRM.
Т.е. если хотя бы один из запросов к CRM превысит таймаут в 1 секунду - пользователю будет выводиться: сервер сейчас под нагрузкой, зайдите позже.

ДОЛГОСРОЧНОЕ РЕШЕНИЕ:
1)Пересмотреть логику взаимодействия с CRM(уменьшить число запросов)
2)Максимально облегчить Post запрос, а остальные запросы сделать асинхронными
3)Кэшировать данные 
4)Горизонтальное масштабирование: поднять дополнительный сервер + поставить балансировщик.

`




