# Get All Visible Venue

Get the details of the venues set to visible. You can use query params to get the child venues of particular parent venues as well. 

**URL** : `/api/v1/venue/search`

**Method** : `GET`

**Auth required** : NO

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Content examples**

**URL** : `/api/v1/venue/search`

```json
{
    "venues": [
        {
            "id": "6100d84eb4051df2f0baef1f",
            "name": "Comm Hall",
            "capacity": 4,
            "description": "Just a place in KE will low ceilings.",
            "childVenues": [
                {
                    "priorityEmails": [],
                    "visible": true,
                    "isChildVenue": true,
                    "childVenues": [],
                    "_id": "6102602857bab95b394ae1ee",
                    "name": "Comm Hall A",
                    "capacity": 1,
                    "openingHours": "8am-11pm",
                    "description": "stage part of comm hall",
                    "parentVenue": "6100d84eb4051df2f0baef1f",
                    "createdAt": "2021-07-29T08:00:40.011Z",
                    "updatedAt": "2021-08-02T16:52:37.152Z",
                    "__v": 0
                },
                {
                    "priorityEmails": [],
                    "visible": false,
                    "isChildVenue": true,
                    "childVenues": [],
                    "_id": "61057f55199c320b953b16bb",
                    "name": "Comm Hall B",
                    "capacity": 2,
                    "openingHours": "8am-11pm",
                    "description": "back part of comm hall",
                    "parentVenue": "6100d84eb4051df2f0baef1f",
                    "createdAt": "2021-07-31T16:50:29.454Z",
                    "updatedAt": "2021-08-02T16:52:42.117Z",
                    "__v": 0
                },
                {
                    "priorityEmails": [],
                    "visible": true,
                    "isChildVenue": true,
                    "childVenues": [],
                    "_id": "61066c18d5c2491eca67d0a2",
                    "name": "Comm Hall C",
                    "capacity": 2,
                    "openingHours": "8am-11pm",
                    "description": "Middle of comm hall",
                    "parentVenue": "6100d84eb4051df2f0baef1f",
                    "createdAt": "2021-08-01T09:40:40.944Z",
                    "updatedAt": "2021-08-02T16:52:37.152Z",
                    "__v": 0
                }
            ],
            "visible": true
        },
        {
            "id": "61022836ef227f554ee007d1",
            "name": "Tennis Court",
            "capacity": 2,
            "description": "just a place to play tennis",
            "childVenues": [
                {
                    "priorityEmails": [],
                    "visible": true,
                    "isChildVenue": true,
                    "childVenues": [],
                    "_id": "6105947646df2511920f222f",
                    "name": "Tennis Court 1",
                    "capacity": 1,
                    "openingHours": "7am - 11pm",
                    "description": "One of the tennis courts",
                    "parentVenue": "61022836ef227f554ee007d1",
                    "createdAt": "2021-07-31T18:20:38.728Z",
                    "updatedAt": "2021-08-02T16:30:39.075Z",
                    "__v": 0
                }
            ],
            "visible": true
        },
        {
            "id": "6102602857bab95b394ae1ee",
            "name": "Comm Hall A",
            "capacity": 1,
            "description": "stage part of comm hall",
            "childVenues": [],
            "visible": true
        },
        {
            "id": "6102f712f8fa896f2f44f1e2",
            "name": "TEST",
            "capacity": 1,
            "description": "TEST",
            "childVenues": [],
            "visible": true
        },
        {
            "id": "6105947646df2511920f222f",
            "name": "Tennis Court 1",
            "capacity": 1,
            "description": "One of the tennis courts",
            "childVenues": [],
            "visible": true
        },
        {
            "id": "61066c18d5c2491eca67d0a2",
            "name": "Comm Hall C",
            "capacity": 2,
            "description": "Middle of comm hall",
            "childVenues": [],
            "visible": true
        },
        {
            "id": "6106da7e48fdff1f8d065587",
            "name": "Basketball Court",
            "capacity": 10,
            "description": "Lights off whenever OHS wants",
            "childVenues": [
                {
                    "priorityEmails": [],
                    "visible": true,
                    "isChildVenue": true,
                    "childVenues": [],
                    "_id": "6106db0948fdff1f8d065588",
                    "name": "Basketball Court A",
                    "capacity": 5,
                    "openingHours": "7am - 11pm",
                    "description": "Half nearer to the tennis court",
                    "parentVenue": "6106da7e48fdff1f8d065587",
                    "createdAt": "2021-08-01T17:34:01.526Z",
                    "updatedAt": "2021-08-01T17:39:47.143Z",
                    "__v": 0
                }
            ],
            "visible": true
        },
        {
            "id": "6106db0948fdff1f8d065588",
            "name": "Basketball Court A",
            "capacity": 5,
            "description": "Half nearer to the tennis court",
            "childVenues": [],
            "visible": true
        }
    ]
}
```

**URL** : `/api/v1/venue/search?parentVenue=6100d84eb4051df2f0baef1f`

** Gets all child venue with parent venue id that is given
```json
{
    "venues": [
        {
            "id": "6102602857bab95b394ae1ee",
            "name": "Comm Hall A",
            "capacity": 1,
            "description": "stage part of comm hall",
            "childVenues": [],
            "visible": true
        },
        {
            "id": "61066c18d5c2491eca67d0a2",
            "name": "Comm Hall C",
            "capacity": 2,
            "description": "Middle of comm hall",
            "childVenues": [],
            "visible": true
        }
    ]
}
```

## Notes

* This API only returns venues that are set to visible