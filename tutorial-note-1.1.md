다음과 같은 Member 도메인이 있다고 가정한다.
```java
@Entity
public class Member {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private int point;
    private int money;

    @Enumerated(EnumType.STRING)
    private Grade grade;

    protected Member() { }

    public Member(String name) {
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
    
    public int getPoint() {
        return point;
    }

    public int getMoney() {
        return money;
    }

    public Grade getGrade() {
        return grade;
    }
    
    public void changeGrade(Grade grade) {
        this.grade = grade;
    }

    public int getRefundForResignation() throws Exception {
        int result = 0;
        if (isVip()) {
            result = point + money + 2000;
        } else if (isBlack()) {
            result = money + 1000;
        } else if (isWhite()) {
            result = money;
        }
        return result;
    }

    private boolean isVip() {
        return grade == Grade.VIP;
    }

    private boolean isBlack() {
        return grade == Grade.BLACK;
    }

    private boolean isWhite() {
        return grade == Grade.WHITE;
    }
}
```
해당 도메인은 탈퇴 시 등급에 따라 돌려줄 금액을 달리 계산하는 메소드 getRefundForResignation을(를) 가지고 있다.<br>
Member 도메인은 기능이 계속 확장됨에 따라 많은 메소드를 가지게 될 테고, 이들 메소드 역시 등급에 따른 차등 처리를 위해서 위와 같은 조건문을 가지게 될 확률이 크다.<br>
만일 Member 도메인의 등급이 10개라면? 그리고 그 10개의 등급에 따라 각각 처리하는 로직이 다르면?<br>
이런 메소드를 단 3개만 가지고 있어도 해당 도메인에 작성된 코드 라인 수는 꽤나 길어질 것이다.<br>
결국
* 가독성에도 불편함을 주며,
* 예를 들면 VIP등급에 대한 기능 확장 및 변경이 생길 시 신중하게 작업을 했다고 생각했지만 실수로 다른 등급의 기능에도 크고 작은 영향을 끼칠 우려도 있다.

이를 개선하기 위해 상태 패턴이나 전략 패턴과 같은 기법을 적용하자는 제안이 있을지도 모른다.<br>
하지만 이도 결국 기법 적용을 위한 각종 구현체를 N개 마련해야 할 것이며 많은 모듈이 파생되면 오히려 애플리케이션 파악 시 복잡도를 증대시킬 수도 있다.

뭔가 다른 접근법은 없을지 다음과 같이 생각해보았다.
```java
public class VipMember extends Member {
    public VipMember(Member member) {
        super(member);
    }

    @Override
    public int getRefundForResignation() {
        return getPoint() + getMoney() + 2000;
    }
}
```
```java
public class BlackMember extends Member {
    public BlackMember(Member member) {
        super(member);
    }

    @Override
    public int getRefundForResignation() {
        return getMoney() + 1000;
    }
}
```
```java
public class WhiteMember extends Member {
    public WhiteMember(Member member) {
        super(member);
    }

    @Override
    public int getRefundForResignation() throws Exception {
        return getMoney();
    }
}
```
위와 같이 Member를 상속한 구체적인 하위 Member들을 생성한다.<br>
하위 Member들은 속성은 가지고 있지 않으며, 등급에 따른 행위만 각자에 맞게 재정의한다.<br>
Member 도메인의 일부는 다음과 같이 고친다.
```java
public int getRefundForResignation() {
    return 0;
}

protected Member(Member member) {
     this.id = member.getId();
     this.name = member.getName();
     this.grade = member.getGrade();
}

public Member of() {
    if (isVip()) {
        return new VipMember(this);
    } else if (isBlack()) {
        return new BlackMember(this);
    }
    return new WhiteMember(this);
}
```
Member 도메인의 getRefundForResignation 메소드는 최대한 무의미한 행위를 가지게 한다.<br>
하위 Member을(를) 등급에 따라 생성하는 팩토리 메소드를 가지며 Member 타입으로 반환한다.<br>
이렇게 모든 작업을 완료한 후 다음과 같이 Repository를 구현한다.
```java
@Repository
public class MemberJpaRepository {
    @PersistenceContext
    private EntityManager em;

    public List<Member> findAll() {
        return em.createQuery("select m from Member m", Member.class)
                .getResultList().stream()
                .map(member -> member.of())
                .collect(toList());
    }
}
```
지금까지 제안한 방법에 대해 몇 가지 정리를 해보면 다음과 같다.
* 하위 Member 도메인은 Read 모델이며 영속화를 위해서는 순수한 Member Entity 도메인을 활용해야 한다.
* 하위 Member 도메인은 Member 타입으로만 사용하면 되고 행위는 다형성을 통해 각각 알맞게 실행된다.
* Member 도메인에 등급과 관련한 새로운 행위가 추가되면 모든 하위 Member 도메인은 해당 행위를 추가하고 재정의 해야 한다.
* 하위 Member 도메인이 나눠져 있고 행위 역시 각 하위 도메인에 독립적으로 존재하므로 작업시 타 등급 로직에 영향을 끼칠 우려가 적다.
* 복잡한 기법이 적용되지 않은 비교적 단순한 형태의 객체라서 파악하기 좋다.