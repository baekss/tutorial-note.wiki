다음과 같은 Member 도메인이 있다고 가정한다.
```java
@Entity
@Inheritance(strategy=InheritanceType.JOINED)
public class Member {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Grade grade;

    @OneToMany(mappedBy = "member", cascade = CascadeType.PERSIST)
    private List<Picture> pictures = new ArrayList<>();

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

    public void changeGrade(Grade grade) {
        this.grade = grade;
    }

    public void addPicture(Picture picture) {
        pictures.add(picture);
        picture.linkMember(this);
    }

    public void applyBenefit() throws Exception {
        if (grade == Grade.VIP) {
            // VIP에 해당하는 혜택 적용
        } else if (grade == Grade.BLACK) {
            // BLACK에 해당하는 혜택 적용
        } else if (grade == Grade.WHITE) {
            throw new OperationNotSupportedException("혜택 적용 대상 등급이 아닙니다");
        }
    }

    public List<Picture> removePicture() {
        return pictures.stream()
                .filter(p -> p.isUsable())
                .collect(toList());
    }
}
```
식별자(id), 이름(name), 등급(grade), 사진들(pictures) 속성을 가지고 있으며, 등급에 따라 행위 결과가 달라지는 applyBenefit 메소드가 관찰된다.<br>
해당 도메인에서 생각해 볼 부분은 등급에 따라 실행하려는 로직에 차이가 있어서 조건문을 이용해 해결하는 부분이다.<br>
Member 도메인은 기능이 계속 확장됨에 따라 많은 메소드를 가지게 될 테고, 이들 메소드 역시 등급에 따른 처리를 위해 조건문을 가지게 될 확률이 크다.<br>
만일 Member 도메인의 등급이 10개라면? 그리고 그 10개의 등급에 따라 각각 처리하는 로직이 다르면?<br>
이런 메소드를 단 3개만 가지고 있어도 해당 도메인에 작성된 코드 라인 수는 꽤나 길어질 것이다.<br>
결국
* 가독성에도 불편함을 주며,
* 예를 들면 VIP등급에 대한 기능 확장 및 변경이 생길 시 신중하게 작업을 했다고 생각했지만 실수로 다른 등급의 기능에도 크고 작은 영향을 끼친 결과가 생길 우려도 있다.

이를 개선하기 위해 전략 패턴을 적용하자는 제안이 있을지도 모른다.<br>
하지만 이도 결국 전략 패턴으로 사용할 구현체를 N개 마련하고, 응용 서비스 메소드 안에서 조건문을 이용해 도메인의 메소드 또는 생성자의 인자 값으로 전략 구현체를 할당해 활용되게 할 것이다.

뭔가 다른 접근법은 없을지 다음과 같이 생각해보자.