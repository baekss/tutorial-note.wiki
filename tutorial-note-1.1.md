다음 Member 도메인을 살펴보자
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
