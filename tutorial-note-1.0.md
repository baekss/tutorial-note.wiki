[next-step](https://edu.nextstep.camp/) 에서 실시하는 교육을 통해 좋은 개발자의 기준에 대한 나의 생각 변화를 간단하게 정리하여 보았다.

다음과 같은 코드가 있다고 가정해 본다.
```java
@Service
@Transactional
public class MemberService {
    private final MemberRepository memberRepository;

    public MemberService(final MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    public Member save(Member member) {
        // synchronized의 효과는 동일 was(JVM)에서 유효함
        // ex. 10대의 was에서 완전 동일한 타임에 호출시 인원 체크 보장 안됨
        // commit은 MemberService의 Proxy 객체에서 발생함
        // read committed를 고려하여 checkMemberCount 결과 예측
        synchronized (this) {
            if (checkMemberCount()) {
                throw new RuntimeException("인원 초과");
            }
            return memberRepository.save(member);
        }
    }

    public List<Picture> removePictureTemporarily(Long id) {
        Member member = memberRepository.findById(id)
                .orElseThrow(NoSuchElementException::new);
        // ConcurrentModificationException 회피를 위해 CopyOnWriteArrayList 전환
        return removePicture(new CopyOnWriteArrayList<>(member.getPictures()));
    }

    public boolean checkMemberCount() {
        return memberRepository.count() > 100;
    }

    public List<Picture> removePicture(List<Picture> pictures) {
        for (Picture p : pictures) {
            if (!p.isUsable()) {
                pictures.remove(p);
            }
        }
        return pictures;
    }
}
```
여기서 살펴 볼 부분은 save 메소드와 removePictureTemporarily 메소드의 주석들이다.<br>
* 뭔가 synchronized 키워드에 대한 이해를 바탕으로 운영환경시 유의할 상황에 대해서도 언급하고..<br>
* @Transactional에 의한 proxy bean의 존재, 트랜잭션 격리수준에 대해서도 이해하고 있는 듯 하고..<br>
* Collection Fail Fast에 대해서도 알고 대처하는 모습을 보인다..<br>

나는 6년 가까이 웹 개발자로 일하면서 좋은 개발자로 인식되기 위한 요건은 java언어와 프레임워크 방면으로 지식을 잘 쌓고 이를 바탕으로 애플리케이션을 완성하는 것! 까지라 여겼다.<br>
하지만 next-step에서 실시하는 교육을 통해 초점을 맞춰야 하는 부분에 대해서 변화가 생겼다.<br>
좋은 개발자의 주요 요건은 협업에 좋게, 확장성에 좋게, 테스트에 좋게, 코드 가독성 좋게, 유지보수에 좋게 애플리케이션을 완성하는 것 이었다.<br>

다음을 살펴보자.
```java
public List<Picture> removePictureTemporarily(Long id) {
    Member member = memberRepository.findById(id)
                .orElseThrow(NoSuchElementException::new);
    // ConcurrentModificationException 회피를 위해 CopyOnWriteArrayList 전환
    return removePicture(new CopyOnWriteArrayList<>(member.getPictures()));
}
```
Member 도메인이 가진 pictures에 변화를 가하는 주체가 응용 서비스의 메소드이다.<br>
이런 형태가 과연 바람직한 형태라 할 수 있을까?<br>
Member 도메인의 속성에 대해 무언가 처리할게 있으면 해당 도메인 스스로가 처리하면 된다.<br>
위와 같은 상황에서는
* removePicture 행위를 달성하기 위해서 Member 도메인과 응용 서비스의 메소드는 항상 묶여서 설명되어야 하며,
* 테스트시에도 Member 도메인만 가지고는 해당 기능의 테스트는 어려움이 있다.<br>

MemberService의 removePictureTemporarily 메소드는 다음과 같이 개선할 수 있다.
```java
public List<Picture> removePictureTemporarily(Long id) {
    Member member = memberRepository.findById(id)
                .orElseThrow(NoSuchElementException::new);
    return member.removePicture();
}
```
Member 도메인은 다음과 같은 메소드를 가진다.
```java
public List<Picture> removePicture() {
    return pictures.stream()
            .filter(p -> p.isUsable())
            .collect(toList());
}
```
이제 Member 도메인은 스스로가 주체가 되어 자신의 속성에 대한 처리를 수행할 수 있게 되었다.<br>
removePicture 행위 내부 로직도 의도한 목적을 달성하는데 문제가 없다면, 이슈(e.g. Collection Fail Fast)를 잠재적으로 가지고 있는 코드보단 해당 이슈를 간파하고 있지 않은 인원에게 다뤄져도 탈이 없을 코드를 택한다.

다음 글에서 계속..