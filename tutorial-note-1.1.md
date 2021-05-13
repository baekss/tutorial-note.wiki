다음과 같은 Member 도메인이 있다고 가정한다.
```java
@Entity
public class Member {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Grade grade;

    @OneToMany(mappedBy = "member", cascade = CascadeType.PERSIST)
    private List<Picture> pictures = new ArrayList<>();

    protected Member() { }

    public Member(String name, Grade grade) {
        this.name = name;
        this.grade = grade;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public Grade getGrade() {
        return grade;
    }

    public void addPicture(Picture picture) {
        pictures.add(picture);
        picture.linkMember(this);
    }

    public int showMyDiscountRate() {
        if (grade == Grade.VIP) {
            return 50;
        } else if (grade == Grade.BLACK) {
            return 10;
        }
        return 0;
    }

    public void applyBenefit() {
        if (grade == Grade.VIP) {
            // VIP에 해당하는 혜택 적용
        } else if (grade == Grade.BLACK) {
            // BLACK에 해당하는 혜택 적용
        } else if (grade == Grade.WHITE) {
            throw new RuntimeException("혜택 적용 대상 등급이 아닙니다");
        }
    }

    public List<Picture> removePicture() {
        return pictures.stream()
                .filter(p -> p.isUsable())
                .collect(toList());
    }
}
```
식별자(id), 이름(name), 등급(grade), 사진들(pictures) 속성을 가지고 있으며, 등급에 따라 행위 결과가 달라지는 showMyDiscountRate 메소드와 applyBenefit 메소드가 관찰된다.<br>
해당 도메인에서 생각해 볼 부분은 등급에 따라 실행하려는 로직에 차이가 있어서 조건문을 이용해 해결하는 부분이다.<br>
Member 도메인은 기능이 계속 확장됨에 따라 많은 메소드를 가지게 될 테고, 이들 메소드 역시 등급에 따른 처리를 위해 조건문을 가지게 될 확률이 크다.<br>
만일 Member 도메인의 등급이 10개라면? 이런 조건문은 Member 도메인을 이해함에 있어서 코드 가독성에 어려움을br 