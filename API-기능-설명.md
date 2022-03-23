# API Description

## Create 요구 사항

1. 입력된 회원 정보가 Dispatcher Servlet을 통해 Post요청 들어온다. 
2. 요청 받은 데이터를 받아와 Service에서 비즈니스 로직을 통해 처리한다.
3. 처리한 데이터를 응답 DTO로 반환하여 클라이언트에게 JSON으로 응답한다.
4. 응답 받은 이메일이 화면에 표시되며 완료된다. ex) email@naver.com 님 가입을 환영합니다! 



- 요청 받는 Controller

```java
@PostMapping
public ResponseEntity<String> register(@Valid @RequestBody final JoinRequest memberDTO) throws DuplicateMemberException {
     Member member = memberDTO.toEntity();
     URI uri = URI.create("/members/findByEmail");
     return ResponseEntity.created(uri).body(memberService.signUp(member));
}
```


- 비즈니스 로직 

```java
// 회원 가입
public String signUp(final Member requestMember) throws DuplicateMemberException {
     isDuplicate(requestMember);

     Member member = Member.builder()
             // ... 빌더 로직


     Member savedMember = memberRepository.save(member);

     return savedMember.getEmail();
}
```

## Update 요구 사항

1. 회원 조회 창에 들어오면 수정을 할 수 있다. 
2. 회원 수정 데이터를 patch를 요청 받아오고 Service에서 비즈니스 로직을 수행한다.
3. 회원 수정이 되면 update 쿼리가 나가고 정보가 변경된다. (이 때 Security Context에 저장된다.)
4. 변경 된 정보를 password를 제외한 나머지 정보를 보여주며 클라이언트가 변경된 정보를 알 수 있게 해준다.



- 요청받는 Controller

```java
@PatchMapping
public ResponseEntity<Void> update(
        @Valid @RequestBody final MemberUpdateDTO updateDTO) throws DuplicateMemberException {
    log.debug("{} : 회원 수정", updateDTO.getEmail());
    memberService.updateMember(updateDTO.toEntity(), getEmail());
    return ResponseEntity.ok().build();
}
```

- 비즈니스 로직

```java
public void updateMember(final Member update, final String email) throws DuplicateMemberException {
    isDuplicate(update);

    Member findMember = memberRepository.findByEmail(email)
            .orElseThrow(() -> new MemberNotFoundException(ErrorCode.MEMBER_NOT_FOUND));

    findMember.update(update, encoder);

    SecurityContextHolder.getContext().setAuthentication(
            new UsernamePasswordAuthenticationToken(update.getEmail(), update.getPassword()));
}
```

## FindOne 요구사항 (개인 조회)

1. 회원 조회하기에 들어가면 이메일, 닉네임, 이름을 조회할 수 있다.

```java
@GetMapping("/email")
public ResponseEntity<MemberResponse> findMember() {
    return ResponseEntity.ok(memberService.findByEmail(getEmail()));
}
```

## FindAll 요구사항 (전체 조회)

1. 