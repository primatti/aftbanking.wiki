h1. Получение информации об отделениях и филиалах банка Получение списка отделений и филиалов банка

*Version:* v0.1

----

{toc:printable=true|style=square|minLevel=2|maxLevel=3|type=list|outline=false|include=.*}

h2. Endpoints

    h3. branches
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /branches
    {code}
    *Summary:* 
    *Description:* Получение информации о всех отделениях и филиалах банка


    h4. Parameters


        h5. Header Parameters
        ||Name||Description||Required||Default||Pattern||
        




    h4. Responses
        *Status Code:* 200
        *Message:*     Successful response with a list of &#x60;Branch&#x60; data
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "Successful response with a list of `Branch` data",
  "schema" : {
    "type" : "object",
    "required" : [ "businessData", "metaData" ],
    "properties" : {
      "metaData" : {
        "type" : "array",
        "items" : {
          "$ref" : "#/definitions/MetaData"
        }
      },
      "businessData" : {
        "type" : "array",
        "items" : {
          "$ref" : "#/definitions/BusinessData"
        }
      }
    },
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 400
        *Message:*     You have sent a request which could not be understood.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "You have sent a request which could not be understood.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "enum" : [ "400" ]
      },
      "title" : {
        "type" : "string",
        "enum" : [ "Bad request" ]
      },
      "description" : {
        "type" : "string",
        "enum" : [ "You have sent a request which could not be understood." ]
      }
    },
    "title" : "400 Error object",
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 408
        *Message:*     Your client has failed to submit a request, and a timeout has occurred.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "Your client has failed to submit a request, and a timeout has occurred.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "enum" : [ "408" ]
      },
      "title" : {
        "type" : "string",
        "enum" : [ "Client timeout" ]
      },
      "description" : {
        "type" : "string",
        "enum" : [ "Your client has failed to submit a request, and a timeout has occurred." ]
      }
    },
    "title" : "408 Error object",
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 429
        *Message:*     You have requested this resource too often. Slow down.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "You have requested this resource too often. Slow down.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "enum" : [ "429" ]
      },
      "title" : {
        "type" : "string",
        "enum" : [ "Too many requests" ]
      },
      "description" : {
        "type" : "string",
        "enum" : [ "You have requested this resource too often. Slow down." ]
      }
    },
    "title" : "429 Error object",
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 500
        *Message:*     An error occurred on the server. No further information is available.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "An error occurred on the server. No further information is available.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "enum" : [ "500" ]
      },
      "title" : {
        "type" : "string",
        "enum" : [ "Internal server error" ]
      },
      "description" : {
        "type" : "string",
        "enum" : [ "An error occurred on the server. No further information is available." ]
      }
    },
    "title" : "500 Error object",
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 503
        *Message:*     The service is temporarily unavailable.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "The service is temporarily unavailable.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "enum" : [ "503" ]
      },
      "title" : {
        "type" : "string",
        "enum" : [ "Service temporarily unavailable" ]
      },
      "description" : {
        "type" : "string",
        "enum" : [ "The service is temporarily unavailable." ]
      }
    },
    "title" : "503 Error object",
    "additionalProperties" : { }
  }
}
        {code}
        *Status Code:* 0
        *Message:*     A standard error response.
        {code:title=Response Type}
map[String, null]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "A standard error response.",
  "headers" : {
    "Strict-Transport-Security" : {
      "type" : "string",
      "description" : "HTTPS strict transport security header"
    },
    "X-Frame-Options" : {
      "type" : "string",
      "description" : "Prevent this request from being loaded in any iframes",
      "default" : "DENY"
    },
    "X-Content-Type-Options" : {
      "type" : "string",
      "description" : "Ensures each page has a content type and prevents browsers from doing MIME type sniffing",
      "default" : "nosniff"
    },
    "Status Code" : {
      "type" : "integer",
      "description" : "The HTTP status code defining the error"
    }
  },
  "schema" : {
    "type" : "object",
    "required" : [ "description", "status", "title" ],
    "properties" : {
      "status" : {
        "type" : "string",
        "description" : "This corresponds to the HTTP status code"
      },
      "title" : {
        "type" : "string",
        "description" : "A short title of the type of error"
      },
      "description" : {
        "type" : "string",
        "description" : "Further details describing the error"
      }
    },
    "title" : "Error object",
    "additionalProperties" : { }
  }
}
        {code}
    ----

h2. Models

        h3. Address
        ||Field Name||Required||Type||Description||
         |inputMode | |String |Атрибут, характеризующий процесс ввода информации об адресе на стороне поставщика информации (Банк, ТРР) |
 |addressLine | |array[String] |Адрес в произвольной форме. Запись может быть разделена на несколько строк |
 |buildingNumber | |String |Номер дома, который идентифицирует положение здания на улице |
 |streetName | |String |Название улицы, проезда, проспекта, площади, набережной и т.д. |
 |townName | |String |Наименование города или населенного пункта. Название застроенной территории, с определенной границей и самоуправлением |
 |district | |String |Наименование района в городе или населенном пункте |
 |countrySubDivision | |array[String] |Определяет регион в стране. Например, область, край, республика, автономная область |
 |country | |String |Страна. Нация со своим правительством, занимающая определенную территорию |
 |zipCode | |String |Почтовый код. Идентификатор состоящий из цифр и/или букв, который добавляется к почтовому адресу для сортировки почты. |
 |geoLocation | |GeoLocation | |
        h3. Availability
        ||Field Name||Required||Type||Description||
         |standardAvailability | |StandardAvailability | |
 |nonStandardAvailability | |NonStandardAvailability | |
        h3. Branch
        ||Field Name||Required||Type||Description||
         |idBank | |String |Идентификатор банка (БИК головной организации) |
 |idBranch | |String |Уникальный номер отделения или филиала |
 |name | |String |Название отделения или филиала финансового учреждения |
 |type | |String |Тип подразделения. Например, для понимания является подразделение физическим или виртуальным |
 |publicAccess | |String |Режим доступа. Публичный  / закрытый (например, территория организации) |
 |photo | |String |Изображение отделения |
 |customerSegment | |array[String] |Сегмент рынка, который филиал может охватывать с точки зрения типа клиента. Сегментация рынка - это маркетинговый термин, относящийся к объединению потенциальных покупателей в группы или сегменты, которые имеют общие потребности и аналогично реагируют на маркетинговые действия. Сегментация рынка позволяет компаниям ориентироваться на разные категории потребителей |
 |service | |array[String] |Услуги, предлагаемые в отделении/филиале. |
 |accessibility | |array[String] |Доступ к услуге или товару. Особенности, которые делают отделение или филиал доступным для людей с ограниченными возможностями |
 |note | |String |Краткое описание услуг и времени доступности |
 |availability | |Availability | |
 |contactInfo | |ContactInfo | |
 |address | |Address | |
        h3. Brand
        ||Field Name||Required||Type||Description||
         |brandName | |String |Наименование бренда, который организация использует для продвижения продуктов и услуг для потребителей |
 |branch | |array[Branch] |Информация, которая идентифицирует отделение или филиал финансового учреждения |
        h3. BusinessData
        ||Field Name||Required||Type||Description||
         |brand | |array[Brand] |Бренд принадлежащий организации |
        h3. ContactInfo
        ||Field Name||Required||Type||Description||
         |contactType | |String |Тип контакта, такой как телефон, факс или электронная почта |
 |contactContent | |String |Информация, которая идентифицирует телефон, факс, электронную почту, как определенно телекоммуникационным оператором |
 |contactDescription | |String |Описание контакта, такое как основной номер телефона, альтернативный номер телефона и т.д. |
        h3. Day
        ||Field Name||Required||Type||Description||
         |notes | |String |Комментариии о конкретном рабочем дне. Например, закрыто во второй половине дня в понедельник |
 |name | |String |День недели |
 |openingHours | |array[OpeningHours] |Время работы подразделения организации |
        h3. GeoLocation
        ||Field Name||Required||Type||Description||
         |geographicCoordinates | |GeographicCoordinates | |
        h3. GeographicCoordinates
        ||Field Name||Required||Type||Description||
         |latitude | |String |Широта, измеренная в десятичных градусах |
 |longitude | |String |Долгота, измеренная в десятичных градусах |
        h3. MetaData
        ||Field Name||Required||Type||Description||
         |LastUpdated | |Date | |
 |TotalResults | |Integer | |
 |Agreement | |String | |
 |License | |String |Лицензия открытого банкинга |
 |TermsOfUse | |String |Условия использования открытого банкинга |
        h3. NonStandardAvailability
        ||Field Name||Required||Type||Description||
         |notes | |String |Примечания о нестандартных часах работы. Например, продление или сокращение рабочего дня в праздничные и предпраздничные дни |
 |endDate | |date |Дата окончания нестандартного слота времени в формате YYYY-MM-DD. |
 |startDate | |date |Дата начала нестандартного слота времени в формате YYYY-MM-DD. |
 |name | |String |Название нестандартного слота времени. Например, новогодние праздники, Рождество. |
 |day | |array[Day] |Информация о рабочем дне |
        h3. OpeningHours
        ||Field Name||Required||Type||Description||
         |openingTime | |String |Время открытия подразделения в формате hh:mm:ss. Начало / окончание календарного дня 00:00:00 &#x3D; начало календарного дня 24:00:00 &#x3D; окончание календарного дня |
 |closingTime | |String |Время закрытия подразделения в формате hh:mm:ss. Начало / окончание календарного дня 00:00:00 &#x3D; начало календарного дня 24:00:00 &#x3D; окончание календарного дня |
        h3. StandardAvailability
        ||Field Name||Required||Type||Description||
         |day | |array[Day] |Информация о рабочем дне |
