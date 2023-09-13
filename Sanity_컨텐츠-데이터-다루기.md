# Sanity_컨텐츠 데이터 다루기

서비스를 만들때, 사용자의 정보나 카드의 정보 등등의 데이터를 적절하게 저장하고 다룰 수 있어야 하였다. 다양한 선택지가 존재하였지만, 데이터베이스가 아닌 cms를 사용하기로 하였다. 

# DataBase vs CMS

DB와 CMS 둘다 데이터를 저장하고 관리하는 시스템이지만, 목적과 기능에서 약간의 차이점이 존재한다. 

CMS는 웹 사이트의 콘텐츠를 관리하는 시스템으로, 비교적 웹 사이트의 콘텐츠를 쉽게 추가, 수정, 삭제할 수 있다는 장점이 있다. 

DB는  cms와 비교하여 조금 더 데이터를 체계적으로 저장하고 효율적으로 관리하는 시스템입니다. 그러다보니 크고 복잡한 데이터를 다루기에 편리하다는 장점이 있다.

| 특징 | CMS | DB |
| --- | --- | --- |
| 목적 | 웹 사이트의 콘텐츠를 관리 | 데이터를 저장하고 관리 |
| 기능 | 콘텐츠의 추가, 수정, 삭제, 웹 디자인 템플릿 제공 | 데이터의 저장, 검색, 관리 |

## **CMS를 선택한 이유**

cachebrain의 경우 저장할 데이터는 유저정보, 학습카드의 문서들 정도로 데이터의 규모가 크지 않고 관리가 어렵지 않다고 판단하였다.

또한, CMS는 다양한 기능을 제공하여 개인 프로젝트에 필요한 기능을 쉽게 추가할 수 있기에 개발 속도를 높일 수 있다.

# Headless CMS_Sanity

CMS를 두가지 분류로 나누어 보자면 Traditional CMS 와 Headless CMS 두가지가 될 것이다. Traditional CMS는 백엔드와 프론트가 CSM에 묶여서 비교적 자유도에서 제한을 받는다. 특히나 프레임워크부분에서도 제약을 받을 수 있다는 점에서 next환경을 구성한 지금 시점에서 이를 도입하는 것은 무리가 있다고 판단하였다.

Headless CMS의 경우 프론트와 백 사이드와 독립적이라는 부분에서 각 위치에서 사용이 가능하다는 점에서 (어떤 기술 스택을 사용하는 지에 관한 점에서) 유연성이 보장된다. 

## Sanity

여러 Headless CMS 서비스 중에서 sanity가 만족도가 높았고 데이터를 관리할 수 있는 tool (sanity-studio)을 제공한다는 점에서 이를 선택하게 되었다. 

# about Sanity

sanity는 content lake라는 클라우드상에 존재하는 데이터 보관소가 존재한다. 이곳에서 데이터가 저장되고 관리된다.  content lake에 접속하기여 데이터를 관리하기 위해서 Sanity에서는  Sanity Studio를 제공한다. 이는 로컬상에서 사용 가능하며 ui로 content-lake를 조작할 수 있다. 당연하게도 Sanity에서 제공하는 api를 사용하여서 sanity의 데이터에 접근할 수 있었다. 

---

# Getting start

로그인 후 프로젝트를 만들어 준다. 이후 적당히 설문 참여해주고.. 진행하면 다운로드 받을 수 있는 명령어를 준다.

![Untitled](Sanity_%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%86%AB%E1%84%8E%E1%85%B3%20%E1%84%83%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%90%E1%85%A5%20%E1%84%83%E1%85%A1%E1%84%85%E1%85%AE%E1%84%80%E1%85%B5%20af078eeaa954464c85b8836b9574270c/Untitled.png)

이후 설치해주면 된다.

## 터미널 질문들

- Would you like to add configuration files for a Sanity project in this Next.js folder? : no

_서버와 통합하고 싶다면 yes, 분리하고 싶다면 no.

- Project output path  : `./sanity-studio`

---

# 구조화

sanity를 처음 설치할 때 만들고 있는 next 환경에 병합할지 따로 만들지를 선택할 수 있다. 이 질문에 대하여 많은 고민을 하게 되었다. 내장한다는 것은 콘텐츠의 관리가 편해지고 데이터의 구조화 및 검색이 용이하다는 장점이 있다고 한다. 다만 프로젝트의 크기가 커지고 프로젝트의 성능이 저하될 수 있다는 단점이 존재한다. 내장하는 것에대한 선택은 핵심적으로 next환경에서는 next관련 내용만 다루고 싶고 sanity의 경우는 sanity끼리 묶어서 관리하는 것이 좋다고 판단하였다. 그러므로 이를 구분해서 따로 관리하기로 하였다. 다만, 같은 git범위 내에서 이를 관리하여 같은 버전관리를 받도록 만들어 주었다. 

```tsx
cachebrain
├── .git
├── sanity-studio
└── src
    ├── app
    └── ...
```

sanity를 동작시킨다면 아래와 같이 독립된 구조를 가지게 될 것이다. 

![Untitled](Sanity_%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%86%AB%E1%84%8E%E1%85%B3%20%E1%84%83%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%90%E1%85%A5%20%E1%84%83%E1%85%A1%E1%84%85%E1%85%AE%E1%84%80%E1%85%B5%20af078eeaa954464c85b8836b9574270c/Untitled%201.png)

여기서 sanity에 접근하는 방식은 정말 다양하다. sanity는 독립되어있기 때문에 sanity에서 제공하는 다양한 api를 사용하기만 하면 어디에 있든 접근이 가능하다. 즉 client상에서도 직접적으로 데이터에 접근이 가능하다.

![Untitled](Sanity_%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%86%AB%E1%84%8E%E1%85%B3%20%E1%84%83%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%90%E1%85%A5%20%E1%84%83%E1%85%A1%E1%84%85%E1%85%AE%E1%84%80%E1%85%B5%20af078eeaa954464c85b8836b9574270c/Untitled%202.png)

하지만 이렇게 되면 서버의 존재에 대해 의문이 생기게 된다. 서버는 앞단에서 들어온 요청을 적절한 프로세싱을 통해 반응해주는 일을 한다. 즉 앞단에서 필요한 일들에 대한 요청을 받고 이에 대해 뒷단에서 처리를 하고 이를 반환하여주므로, 서버를 문지기라고 말해도 될 것이다. 즉 클라이언트상에서 정보를 받아오는 등의 뒷단의 처리가 필요할 때에는 꼭 서버를 통해서 처리를 해야 한다.

![Untitled](Sanity_%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%86%AB%E1%84%8E%E1%85%B3%20%E1%84%83%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%90%E1%85%A5%20%E1%84%83%E1%85%A1%E1%84%85%E1%85%AE%E1%84%80%E1%85%B5%20af078eeaa954464c85b8836b9574270c/Untitled%203.png)

---

# Schema

schemas 폴더 안에 index.ts파일 그 안에는 아래와 같이 배열을 담은 상수변수를 export하고 있다. 이 배열안에 (공식 문서에 나온 스키마를 정의하는 ) 형식에 맞는 객체를 넣어주면, 해당 스키마가 만들어 진다. 

```bash
export const schemaTypes = []
```

각각의 스키마 객체는 따로 파일을 분리해서 수입하는 방식으로 관리해주자.

기본적으로 스키마를 정의하는 객체는 아래의 구조를 가진다. 

```jsx
// schemas/pet.js
export default {
  name: 'pet',
  type: 'document',
	title: 'Pet',
  fields: [
    {
      name: 'name',
      type: 'string',
      title: 'Name'
    }
  ]
}
```

형태는 noSQL 데이터베이스와 유사하며, collection을 만드는 과정과 동일하다. title은 studio의 ui에서 보일 타이틀이고, name은 이 값을 가져오기 위한 key의 값이다. fields에 스키마 타입들을 객체 배열로 정의해주면 된다.

field의 type별로 필요한 프로퍼티가 다르므로 [reference페이지](https://www.sanity.io/docs/reference)에 가서 확인하며 만들어 가는 것이 좋을 것 같다.

추가적으로 doctype은 하나의 type이 될 수 있다. 이는 레퍼런스 타입의 필드를 만들 시 to[] 의 {type} 에 넣을 수 있다. 

- ( reference array type | validation )예시
    
    ```jsx
    // 1
    export default {
      //collection을 정의한다.
      name: 'user',
      title: 'User',
      type: 'document',
      //collection의 필드의 내용을 정의한다.
      fields: [
        {
          //title은 studio의 ui에서 보는 이름. 대체로 대문자로 시작
          title: 'Username',
          //name은 실제 db의 key. 대체로 소문자로 시작
          name: 'username',
          type: 'string',
        },
        {
          title: 'following',
          name: 'following',
          type: 'array',
          of: [{type: 'reference', to: [{type: 'user'}]}],
          validaton: (Rule) => Rule.unique(),
        },
        {
          title: 'followers',
          name: 'followers',
          type: 'array',
          of: [{type: 'reference', to: [{type: 'user'}]}],
          validaton: (Rule) => Rule.unique(),
        },
        {
          title: 'Bookmar',
          name: 'bookmark',
          type: 'array',
          of: [
            {
              type: 'reference',
              to: [{type: 'post'}],
            },
          ],
        },
      ],
    }
    ```
    
    ```jsx
    // 2
    export default {
      title: 'Post',
      name: 'post',
      type: 'document',
      field: [
        {
          title: 'Author',
          name: 'author',
          type: 'reference',
          to: [{type: 'user'}],
        },
        {
          title: 'Photo',
          name: 'photo',
          type: 'image',
        },
        {
          title: 'Likes',
          name: 'likes',
          type: 'array',
          of: [{type: 'reference', to: [{type: 'user'}]}],
          validation: (Rule) => Rule.unique(),
        },
        {
          titlt: 'Comments',
          name: 'comments',
          type: 'array',
          of: [
            {
              title: 'Comment',
              name: 'comment',
              type: 'document',
              field: [
                {
                  title: 'Author',
                  name: 'author',
                  type: 'string',
                },
                {
                  title: 'Comment',
                  name: 'comment',
                  type: 'string',
                },
              ],
            },
          ],
        },
      ],
    }
    ```
    

만든 내용들을 schemaTypes에 배열의 원소로서 넣어주게 되면 해당하는 스키마가 만들어 진다. 이후 yarn dev 를 통하여 열게 되면 해당 스키마에 맞는 내용을 추가할 수 있다. 

> **Sanity - Studio**
실행시 localhost환경에서 실행된다. sanity-studio의 pakeage.json을 보면 이 또한 React로 만들어져 있다는 것을 알 수 있다. doc에서도 이는 SPA이며, 웹을 사용할 수 있는 모든 호스트에서 사용 가능하다고 한다.(studio = 로컬에서 돌아가는 데이터 편집용 웹 어플리케이션) 물론 local상에서 실행되는 것 처럼 보이지만 데이터는 절대 로컬상에 저장되지 않는다. Content Lake 라고 하는 Sanity의 호스트된 api들을 제공하는 곳과 실시간으로 동기화 된다고 한다. 만약 우리가 CLI환경에서 실행시 그냥 studio 파일이 컴파일 되고 실행되는 것 뿐이고, 여기서 행하는 모든 일들은 클라우드상에서 동시 작업된다고 한다.
> 

## 스키마 구성

3개의 문서를 구성하였다. 

![Untitled](Sanity_%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%86%AB%E1%84%8E%E1%85%B3%20%E1%84%83%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%90%E1%85%A5%20%E1%84%83%E1%85%A1%E1%84%85%E1%85%AE%E1%84%80%E1%85%B5%20af078eeaa954464c85b8836b9574270c/Untitled%204.png)

- user

```tsx

```

유저의 정보를 문서(documents)로 가지는 컨텐트(Content)이다. 

- card

```tsx

```

카드의 정보를 가지는 컨텐츠이다.

- learningCard

```tsx

```

유저가 특정 카드를 학습하고자 한다면 만들어지며, 해당하는 카드의 컨텐츠가 복사되고, 추가로 진행도(process)가 추가된다. 

---

# [Connection](https://www.sanity.io/docs/js-client)

content-lake와 프로젝트를 연결하기 위해서는 모듈을 다운받아야 한다.

```tsx
yarn add @sanity/client
```

이후 client를 초기화 해주고 사용하면 된다. 결국 content-lake와 연동한다는 것은 정보를 관리하는 api를 만드는 것이므로 해당 파일을 service라는 폴더로 따로 빼주었다. 

```tsx
// sanity.js
import {createClient} from '@sanity/client'
// Import using ESM URL imports in environments that supports it:
// import {createClient} from 'https://esm.sh/@sanity/client'

export const client = createClient({
  projectId: 'your-project-id',
  dataset: 'your-dataset-name',
  useCdn: true, // set to `false` to bypass the edge cache
  apiVersion: '2023-05-03', // use current date (YYYY-MM-DD) to target the latest API version
  // token: process.env.SANITY_SECRET_TOKEN // Only if you want to update content with the client
})

// uses GROQ to query content: https://www.sanity.io/docs/groq
export async function getPosts() {
  const posts = await client.fetch('*[_type == "post"]')
  return posts
}

export async function createPost(post: Post) {
  const result = client.create(post)
  return result
}

export async function updateDocumentTitle(_id, title) {
  const result = client.patch(_id).set({title})
  return result
}
```

```tsx
//src/service/snaity.ts
import { createClient } from "@sanity/client";

export const client = createClient({
  projectId: process.env.SANITY_PROJECT_ID,
  dataset: process.env.SANITY_DATASET,
  useCdn: true,
  apiVersion: "2023-09-07",
  token: process.env.SANITY_SECRET_TOKEN,
});
```

이후 사용 용도에 맞추어 sanity에서 제공하는 api를 사용하면 된다. 

## GROG

## patch()
