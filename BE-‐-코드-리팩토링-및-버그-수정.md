# 🛠️ 코드 리팩토링

+ ### 관리자 측 회원목록에서 탈퇴회원 제외한 목록 불러옴
관리자 페이지에서 회원 목록을 조회할 때, 탈퇴 회원도 포함하여 모든 회원을 불러와야 하는데 탈퇴 회원을 제외한 목록만 가져오는 문제가 발생했습니다.

우선 User 테이블의 del_date 컬럼에 날짜가 저장되어 있다면 해당 회원을 탈퇴 회원으로 간주하고 있었습니다.

원인을 계속해서 찾아본 결과, User 엔티티에 __@Where(clause="del_date is null")__ 조건이 붙어 있었습니다. 이 조건을 __주석__ 처리하니 탈퇴 회원을 포함한 모든 회원 목록을 가져올 수 있었습니다.

<br>

+ ### 스케쥴러 작동 오류
데이터 수집을 위해 스케줄러를 사용하는 과정에서 데이터가 2번 들어오는 문제를 확인했습니다. 

먼저 time-zone 설정 문제로 인식하여 "Asia/Seoul"로 설정했지만, 결과는 여전히 같았습니다.

스케줄러를 위한 ScheduleConfig 클래스를 별도로 작성하고 @EnableScheduling 어노테이션을 사용하여 데이터를 수집했습니다. 

그러나 메인 애플리케이션에도 @EnableScheduling 어노테이션이 사용되고 있었습니다.

메인 애플리케이션의 @EnableScheduling 어노테이션을 삭제하고, 스케줄러를 사용하는 모든 메서드를 __ScheduleConfig 클래스에 모아두는 것__ 으로 수정했습니다.

이렇게 함으로써 데이터가 하나씩 정상적으로 저장되는 것을 확인할 수 있었고,

 __코드의 유지보수성을 높이고, 중복을 최소화하고, 가독성을 향상시킬 뿐만 아니라 유연성을 높일 수 있는 장점__ 도 함께 얻을 수 있었습니다.

<br>

# 🛠️ 버그 수정
+ ### DB에서 만료된 일부 refresh토큰 삭제 실패
Refresh 엔티티에서 만료일(expiration)을 String으로 설정했습니다. 

DB에는 "%a %b %d %H:%i:%s KST %Y" 또는 "%a %b %d %H:%i:%s UTC %Y"의 형태로 저장되었습니다.

그래서 만료된 토큰을 삭제하는 쿼리를 이런 형식으로 작성하였습니다.

```java
@Transactional
@Modifying
@Query(value = "DELETE FROM refresh WHERE " +
      "(STR_TO_DATE(rt.expiration, '%a %b %d %H:%i:%s KST %Y') < NOW()) " +
      "OR (STR_TO_DATE(rt.expiration, '%a %b %d %H:%i:%s UTC %Y') < NOW())", nativeQuery = true)
void deleteExpiredTokens();
```

우선 Spring Scheduler를 이용한 설정으로는 자정마다 해당 쿼리에 해당하는 데이터가 삭제되도록 하였습니다.

이렇게 했을 시 "%a %b %d %H:%i:%s KST %Y"로 저장되어있는 데이터는 잘 삭제되지만, "%a %b %d %H:%i:%s UTC %Y"로 저장되어있는 데이터는 삭제되지 않는 문제가 발생했습니다.

서버의 time-zone을 "Asia/Seoul"로 설정해줬지만 문제가 지속되었습니다. 이 설정은 데이터베이스 쿼리에는 직접적인 영향을 주지 않는다는 것을 알게되었습니다.

결국 만료일을 __String이 아닌 Date 타입으로 변경__ 하고 "%Y-%m-%d %H:%i:%s" 형식으로 저장되도록 수정했습니다.

삭제하는 쿼리도 그에 맞춰 수정해주었습니다.

```java
@Transactional
@Modifying
@Query(value = "DELETE FROM refresh WHERE STR_TO_DATE(expiration, '%Y-%m-%d %H:%i:%s') <= NOW()", nativeQuery = true)
void deleteExpiredTokens();
```

<br>

이렇게 해주었으나 또 다른 문제가 발생하였습니다. DB에서 실행해보니 이러한 에러가 발생했습니다.

[ delete from refresh where STR_TO_DATE(expiration, '%Y-%m-%d %H:%i:%s') <= NOW() Error Code: 1175. You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column To disable safe mode, toggle the option in Preferences -> SQL Editor and reconnect.]

이 오류는 MariaDB의 "safe update mode"로 인한 오류인데, __"safe update mode"__ __오류를 해결하기 위해서 WHERE 절에__ **"LIMIT"를 추가**하여 일부 행만 삭제할 수 있도록 수정하였습니다.

```java
@Transactional
@Modifying
@Query(value = "DELETE FROM refresh WHERE STR_TO_DATE(expiration, '%Y-%m-%d %H:%i:%s') <= NOW() LIMIT 100", nativeQuery = true)
void deleteExpiredTokens();
```

__"LIMIT 100"을 주어 해당하는 데이터가 최대 100개까지 삭제되도록 설정__ 하였습니다. 이로 인해 해당 데이터가 정상적으로 삭제되며 문제를 해결할 수 있었습니다.

<br>


