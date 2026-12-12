# 타원 곡선

`secp256k1` 타원 곡선에서 ECDSA 서명을 만들고 검증하는 C 라이브러리입니다. 비밀키에서 공개키를 계산할 수 있으며, Schnorr 서명, ECDH 키 교환, MuSig2 다중서명은 모듈로 제공됩니다.

## 빠른 시작

C 컴파일러, Git, CMake 3.22 이상이 필요합니다. GitHub의 **Code** 메뉴에서 저장소 주소를 복사해 클론한 뒤, 저장소 디렉터리에서 실행하세요.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSECP256K1_BUILD_EXAMPLES=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

ECDSA 예제는 키 생성, 메시지 해시 서명, 서명 검증을 순서대로 보여 줍니다. 개별 예제만 다시 실행하려면 다음 명령을 사용하세요.

```sh
ctest --test-dir build -R '^secp256k1\.example\.ecdsa$' --verbose
```

## C API와 예제

| 기능 | 공개 헤더 | 예제 |
| --- | --- | --- |
| ECDSA 서명·검증, 키 생성·직렬화 | [`secp256k1.h`](include/secp256k1.h) | [`ecdsa.c`](examples/ecdsa.c) |
| Schnorr 서명·검증 (BIP340) | [`secp256k1_schnorrsig.h`](include/secp256k1_schnorrsig.h) | [`schnorr.c`](examples/schnorr.c) |
| ECDH 공유 비밀 도출 | [`secp256k1_ecdh.h`](include/secp256k1_ecdh.h) | [`ecdh.c`](examples/ecdh.c) |
| MuSig2 다중서명 (BIP327) | [`secp256k1_musig.h`](include/secp256k1_musig.h) | [`musig.c`](examples/musig.c) |
| ElligatorSwift 키 교환 (BIP324) | [`secp256k1_ellswift.h`](include/secp256k1_ellswift.h) | [`ellswift.c`](examples/ellswift.c) |
| Silent Payments (BIP352) | [`secp256k1_silentpayments.h`](include/secp256k1_silentpayments.h) | [`silentpayments.c`](examples/silentpayments.c) |

ECDSA API에는 32바이트 메시지 해시를 전달합니다. 애플리케이션에서 사용하는 프로토콜의 해시 규칙을 따르세요. 모듈 선택과 빌드 옵션은 `cmake -S . -B build -LH`로 확인할 수 있습니다.

## 원본과 라이선스

Bitcoin Core의 공개 소스에서 가져왔으며, 위 빌드 절차는 `v0.8.0`에서 확인했습니다. 릴리스 서명 검증과 Autotools·Windows 빌드는 원본 문서를 참고하세요. [원본 저장소](https://github.com/bitcoin-core/secp256k1) · [v0.8.0 릴리스](https://github.com/bitcoin-core/secp256k1/releases/tag/v0.8.0) · [빌드 문서](https://github.com/bitcoin-core/secp256k1/blob/v0.8.0/README.md) · [보안 정책](https://github.com/bitcoin-core/secp256k1/blob/v0.8.0/SECURITY.md)

소스는 MIT 라이선스로 배포됩니다. [라이선스 및 저작권 고지](COPYING)
