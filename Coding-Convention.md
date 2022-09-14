# 파이썬 기본 스타일
### 들여쓰기
- 탭을 사용하거나 탭과 스페이스를 섞어서 사용하지 마세요.
- 코드를 작성할 때 4 칸 들여쓰기를 하세요.
- 여러 원소를 나열할 때 후행 쉼표는 ], ), } 와 같이 컨테이너를 닫는 토큰이 마지막 원소와 같은 줄에 있지 않을 때만 권장됩니다.

<br>
<br>
### 세미콜론
* 세미콜론을 이용해서 문장을 끝내거나 한 줄에 2개의 구문을 작성하지 마세요.

###
### 명명규칙
- 함수나 변수명, 파일명, 패키지명은 기본적으로 lower_snake_case 를 사용합니다. 
- 예외적으로 클래스명은 CapCamel 을 사용하며, 클래스/글로벌 상수는 CAP_WITH_UNDER을 사용합니다. (아래 표 참조)

![image](https://user-images.githubusercontent.com/51030319/190066727-259c78ff-aa77-49cb-8754-57e60b5267b8.png)

<br>
<br>

### import 규칙
- import문을 사용할때 package와 module을 대상으로만 사용해야하고 각각의 클래스나 함수에 대해 사용하면 안됩니다.
- imports는 개별적인 라인에 두어야 합니다.
[typing imports에 대한 예외가 있습니다.](https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/#s3.19.12-imports).

```
// 올바른 예
import os
import sys
from typing import Mapping, Sequence

// 부적절한 예
import os, sys
```
<br>
<br>

### 코드 길이
* 최대 줄 길이는 80자 입니다.  
   * 예외
      * 긴 import 구문
      * URLs, 경로이름, 또는 주석의 긴 플래그
      * 경로이름이나 URLs와 같은 공백을 포함하지 않는 긴 모듈수준 문자상수는 여러 줄에 나누어 기록하기 불편할 경우
      * Pylint 비활성화 주석문 (e.g.: # pylint: disable=invalid-name)

* 3개 이상의 컨텍스트 매니저를 요구하는 with 구문을 제외하고 백슬래쉬(\) 를 이용한 문장연장을 사용하지 마세요.
* 필요하다면, 구문 양쪽에 추가로 괄호를 더할 수 있습니다.
```
//올바른 예
foo_bar(self, width, height, color='black', design=None, x='foo',
emphasis=None, highlight=0)

    if (width == 0 and height == 0 and
        color == 'red' and emphasis == 'strong'):
```
* 만약 리터럴 문자열을 한 줄에 표현하기 어렵다면 아래와 같이 괄호를 이용하여 묵시적 라인결합을 사용하세요.

```
x = ('This will build a very long long '
    'long long long long long long string')
```

* 주석의 경우 긴 URLs 들은 한줄에 표현하세요.

```
//올바른 예
# See details at
# http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html

//부적절한 예
# See deta ils at
# http://www.example.com/us/developer/documentation/api/content/\
# v2.0/csv_file_name_extension_full_specification.html
```

### 괄호 이용 요령
* 괄호를 적게 사용하세요.
* 필요하지는 않지만 튜플의 양쪽에 괄호를 사용하는 경우는 무방합니다.
* 하지만 묵시적 문장연장이나 튜플을 나타내기 위한 상황을 제외하고 리턴문이나 조건문에는 사용하지 마세요.
'''
//올바른 예
if foo:
    bar()
while x:
    x = bar()
if x and y:
    bar()
if not x:
    bar()
# For a 1 item tuple the ()s are more visually obvious than the comma.
onesie = (foo,)
return foo
return spam, beans
return (spam, beans)
for (x, y) in dict.items(): ...

//부적절한 예
if (x):
    bar()
if not(x):
    bar()
return (foo)
'''

### map(), filter(), lambda 문의 사용
* 리스트와 딕셔너리, comprehesion, 제네레이터 표현식을 표현함에 있어서 복잡하지 않은 상황에서 사용하세요.
* 람다 함수의 경우, 한 줄 작성에 사용하세요.

```
//올바른 예
result = []
for x in range(10):
    for y in range(5):
        if x * y > 10:
            result.append((x, y))

return {x: complicated_transform(x)
        for x in long_generator_function(parameter)
        if x is not None}

//부적절한 예
result = [(x, y) for x in range(10) for y in range(5) if x * y > 10]

return ((x, y, z)
        for x in range(5)
        for y in range(5)
        if x != y
        for z in range(5)
        if y != z)
```

# 출처
[구글 Python 스타일 가이드 - 한국어 번역](https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/)