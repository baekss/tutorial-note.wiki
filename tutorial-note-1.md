[next-step](https://edu.nextstep.camp/) 에서 실시하는 교육을 통해 좋은 개발자의 기준에 대한 나의 생각 변화를 간단하게 정리하여 보았다.

본 저장소의 [note1](https://github.com/baekss/tutorial-note/tree/note1) 브랜치를 살펴보면 다음과 같은 코드가 있다.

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
뭔가 synchronized 키워드에 대한 이해를 바탕으로 운영환경시 유의할 상황에 대해서도 언급하고..<br>
@Transactional 어노테이션과 proxy bean의 존재, 트랜잭션 격리수준에 대해서도 이해하고 있는 듯 하고..<br>
Collection Fail Fast에 대해서도 알고 대처하는 모습을 보인다..<br>
나는 약 6년 가까이 웹 개발자로 일하면서 좋은 개발자로 인식되기 위한 요건은 java언어와 프레임워크 등의 지식을 잘 알고 이를 통해 어플을 완성 하는 것! 까지라 여겼다.<br>
하지만 next-step에서 실시하는 교육을 통해 그 생각이 큰 폭으로 바뀌었다.<br>
좋은 개발자가 되기 위한 중요 요건은 협업에 좋게, 어플 확장성에 좋게, 테스트에 좋게, 코드 가독성 좋게, 유지보수 하기 좋게 어플을 완성시키는 것 이었다.<br>

다음을 살펴보자.