Send message to kafka

Url: {baseUrl}api/v1/handle-person   
Method: POST

Request example:   
```json
{
  "status": 200,
  "requestId": "c5474c0d-5992-4f1e-8f60-de41c74f9c7a",
  "likelihood": 0.88,
  "photos": [
    {
      "type": "linkedin",
      "typeId": "linkedin",
      "typeName": "LinkedIn",
      "url": "Test",
      "isPrimary": true
    }
  ],
  "contactInfo": {
    "websites": [
      {
        "url": "some url"
      }
    ],
    "familyName": "Test",
    "fullName": "Test Test",
    "givenName": "Test"
  },
  "organizations": [
    {
      "isPrimary": true,
      "name": "CompanyName",
      "title": "Web Developer",
      "current": true
    }
  ],
  "demographics": {
    "locationDeduced": {
      "normalizedLocation": "Test",
      "deducedLocation": "Test",
      "state": {
        "deduced": true,
        "name": "Test",
        "code": "Null"
      },
      "country": {
        "deduced": false,
        "name": "Test",
        "code": "Test"
      },
      "continent": {
        "deduced": true,
        "name": "Europe"
      },
      "likelihood": 1
    },
    "gender": "Male",
    "locationGeneral": "Test"
  },
  "socialProfiles": [
    {
      "type": "youtube",
      "typeId": "youtube",
      "typeName": "YouTube",
      "url": "https://youtube.com/user/Test",
      "username": "Test"
    }
  ]
}
```