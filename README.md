# FEMxACE - AFIP Invoice Generation System

PostgreSQL 데이터베이스의 `fistmpcab` 테이블에 새로운 레코드가 삽입되면 자동으로 AFIP 웹서비스를 통해 영수증을 발급하고 결과를 데이터베이스에 저장하는 시스템입니다.

## 기능

- PostgreSQL 트리거를 통한 실시간 데이터 감지
- AFIP 웹서비스(WSAE, WSFE)를 통한 영수증 자동 발급
- CAE, vencimiento, 영수증 번호 등 결과 자동 저장
- 오류 처리 및 로깅

## 설치

```bash
npm install
```

## 설정

`config.json` 파일을 편집하여 데이터베이스 및 AFIP 설정을 구성하세요:

```json
{
  "database": {
    "host": "localhost",
    "port": 5432,
    "database": "your_database_name",
    "user": "your_username",
    "password": "your_password"
  },
  "afip": {
    "cuit": "your_cuit_number",
    "certificate": {
      "certPath": "./certs/cert.pem",
      "keyPath": "./certs/key.pem"
    },
    "wsaa": {
      "url": "https://wsaa.afip.gov.ar/ws/services/LoginCms",
      "service": "wsfe"
    },
    "wsfe": {
      "url": "https://servicios1.afip.gov.ar/wsfev1/service.asmx",
      "testing": false
    }
  },
  "table": {
    "name": "fistmpcab",
    "triggerChannel": "fistmpcab_insert"
  }
}
```

### 인증서 설정

AFIP 인증서 파일을 `certs/` 디렉토리에 배치하세요:
- `cert.pem`: 인증서 파일
- `key.pem`: 개인 키 파일

## 빌드

```bash
npm run build
```

## 실행

### 개발 모드
```bash
npm run dev
```

### 프로덕션 모드
```bash
npm start
```

## 데이터베이스 스키마

`fistmpcab` 테이블에 다음 필드가 있어야 합니다 (필드명은 실제 스키마에 맞게 조정 필요):

- `id`: 레코드 ID
- `punto_venta` 또는 `puntoventa`: 판매 지점 번호
- `tipo_comprobante` 또는 `tipocomprobante`: 영수증 유형
- `fecha` 또는 `fecha_comprobante`: 날짜
- `importe_total` 또는 `importetotal`: 총액
- `tipo_doc_receptor` 또는 `tipodocreceptor`: 수신자 문서 유형
- `nro_doc_receptor` 또는 `nrodocreceptor`: 수신자 문서 번호

결과 저장을 위한 필드:
- `cae`: CAE 번호
- `cae_fch_vto`: CAE 만료일
- `numero_comprobante_afip`: AFIP 영수증 번호
- `estado_afip`: 처리 상태 (A: 승인, E: 오류)
- `fecha_procesamiento`: 처리 날짜
- `error_afip`: 오류 메시지 (선택)

## 프로젝트 구조

```
FEMxACE/
├── src/
│   ├── database/
│   │   ├── connection.ts      # 데이터베이스 연결
│   │   └── trigger.ts          # 트리거 리스너
│   ├── afip/
│   │   ├── types.ts            # 타입 정의
│   │   ├── wsaa.ts             # WSAE 클라이언트 (인증)
│   │   └── wsfe.ts             # WSFE 클라이언트 (영수증 발급)
│   ├── services/
│   │   └── invoice.ts          # 영수증 처리 서비스
│   └── index.ts                # 메인 애플리케이션
├── config.json                 # 설정 파일
├── package.json
└── tsconfig.json
```

## 주의사항

1. **XML 파싱**: 현재 구현은 간단한 정규식을 사용합니다. 프로덕션 환경에서는 `xml2js` 같은 라이브러리를 사용하는 것을 권장합니다.

2. **CMS 생성**: WSAE의 CMS 생성 로직은 실제 AFIP 요구사항에 맞게 구현해야 합니다.

3. **필드 매핑**: `InvoiceService.mapRecordToInvoiceData()` 메서드의 필드 매핑은 실제 데이터베이스 스키마에 맞게 조정해야 합니다.

4. **테스트 모드**: AFIP 테스트 환경을 사용하려면 `config.json`에서 `afip.wsfe.testing`을 `true`로 설정하세요.

## 라이선스

ISC

# FEMxACE
