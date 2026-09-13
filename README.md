<div align="center">

# ⚙️ XV6 Multi-Level File Indexing

**XV6 운영체제 파일 시스템에 3-Level 인덱싱 구조 및 대용량 파일 지원 구현**

[![Hits](https://hits.sh/github.com/joejaeyoung/OS-Project_MultiLevelFileSystem.svg)](https://github.com/joejaeyoung/OS-Project_MultiLevelFileSystem)

</div>

---

## 📋 프로젝트 정보

|    항목     | 내용                  |
| :-------: | :------------------ |
|  **분야**   | OS (운영체제)           |
| **개발 기간** | 2025.08             |
| **개발 환경** | Ubuntu Linux + QEMU |

---

## 📖 프로젝트 소개

이 프로젝트는 MIT에서 개발한 교육용 운영체제 **XV6**의 파일 시스템에 **Multi-Level 인덱싱 구조**를 구현한 프로젝트입니다.

기존 XV6의 파일 시스템은 12개의 직접 블록과 1개의 간접 블록(1-level)으로 구성되어 최대 파일 크기가 약 **70KB**로 제한됩니다. 본 프로젝트에서는 inode의 블록 포인터 구조를 **Direct, 1-Level Indirect, 2-Level Indirect, 3-Level Indirect**로 재설계하여 최대 약 **1GB** 크기의 파일을 지원하도록 확장합니다.

### 핵심 구현 사항

- **3-Level 파일 인덱싱** — Direct(6) + 1-Level Indirect(4) + 2-Level Indirect(2) + 3-Level Indirect(1) 구조
- **대용량 파일 지원** — 최대 2,130,438개의 데이터 블록, 약 1GB 파일 크기 지원
- **bmap() 재설계** — 각 인덱싱 레벨별 블록 매핑 및 동적 할당 로직 구현
- **itrunc() 수정** — Direct 및 1-Level Indirect 블록 해제 처리

---

## 🏗️ 아키텍처

### inode는 그대로 두고 슬롯만 다시 나눴다

가장 먼저 고민한 건 "주소 배열을 늘릴 것인가"였습니다. 늘리면 온디스크 `dinode` 크기가 바뀌고, 그러면 inode가 블록에 몇 개 들어가는지부터 mkfs까지 전부 따라 바뀝니다.
그래서 **13칸은 그대로 두고 용도만 재배분**했습니다.

```mermaid
flowchart LR
  subgraph IN["struct dinode.addrs[13] — 크기 불변"]
    D["addrs[0..5]<br/>Direct 6칸"]
    L1["addrs[6..9]<br/>1-Level 4칸"]
    L2["addrs[10..11]<br/>2-Level 2칸"]
    L3["addrs[12]<br/>3-Level 1칸"]
  end
  D --> DB["데이터 블록 6개"]
  L1 --> I1["인덱스 1단<br/>4 × 128 = 512"]
  L2 --> I2["인덱스 2단<br/>2 × 128² = 32,768"]
  L3 --> I3["인덱스 3단<br/>128³ = 2,097,152"]
  style L3 fill:#ffe6cc
```

| 레벨 | 슬롯 | 커버 블록 | 파일 내 블록 번호 | 접근 시 disk I/O |
| --- | --- | ---: | --- | ---: |
| Direct | `addrs[0..5]` | 6 | 0 – 5 | 0 |
| 1-Level | `addrs[6..9]` | 512 | 6 – 517 | 1 |
| 2-Level | `addrs[10..11]` | 32,768 | 518 – 33,285 | 2 |
| 3-Level | `addrs[12]` | 2,097,152 | 33,286 – 2,130,437 | 3 |

**최대 파일 = 2,130,438 블록 ≈ 1.02 GB.** 원본 xv6의 140 블록(약 70 KB)에서 약 15,000배입니다.
대가는 명확합니다. 깊은 레벨일수록 인덱스 블록을 그만큼 더 읽어야 합니다.

### bmap()은 누적 차감으로 단계를 고른다

레벨마다 범위를 따로 계산하지 않고, 앞 단계에서 커버한 만큼 `bn`을 깎아 나갑니다. 각 단계는 자기 구간만 보면 됩니다.

```mermaid
flowchart TB
  S["bmap(ip, bn)"] --> C1{"bn &lt; 6"}
  C1 -->|"예"| R1["addrs[bn]<br/>없으면 balloc"]
  C1 -->|"아니오"| M1["bn -= 6"]
  M1 --> C2{"bn &lt; 4 × 128"}
  C2 -->|"예"| R2["addrs[bn/128 + 6]<br/>→ 인덱스 1단 → 데이터"]
  C2 -->|"아니오"| M2["bn -= 4 × 128"]
  M2 --> C3{"bn &lt; 2 × 128²"}
  C3 -->|"예"| R3["addrs[bn/128² + 10]<br/>→ 1단 → 2단 → 데이터"]
  C3 -->|"아니오"| M3["bn -= 2 × 128²"]
  M3 --> C4{"bn &lt; 128³"}
  C4 -->|"예"| R4["addrs[12]<br/>→ 1단 → 2단 → 3단 → 데이터"]
  C4 -->|"아니오"| P["panic: bmap out of range"]
  style R4 fill:#ffe6cc
```

인덱스 블록은 **필요해질 때 만듭니다.** 엔트리가 0이면 그 자리에서 `balloc` 하고 `log_write`로 기록한 뒤 내려갑니다. 버퍼도 한 번에 하나만 잡고 바로 놓아 줍니다.

### 깨진 엔트리를 미할당으로 보는 방어 분기

인덱스 블록 안의 엔트리를 읽을 때 `0`뿐 아니라 `sb.size` 이상인 값도 미할당으로 취급해 다시 할당합니다.

```c
if((addr = level1[idx]) == 0 || addr >= sb.size){
  level1[idx] = addr = balloc(ip->dev);
  log_write(bp);
}
```

이 가드는 **인덱스 블록 내부 엔트리에만** 걸려 있습니다. `addrs[]` 최상위 슬롯과 Direct 블록은 `== 0`만 봅니다.

### itrunc가 닿는 범위

```mermaid
flowchart LR
  IT["itrunc(ip)"] --> A["addrs[0..5] Direct<br/>bfree"]
  IT --> B["addrs[6..9] 1-Level<br/>엔트리 128개 + 인덱스 블록 bfree"]
  IT -.->|"해제하지 않음"| C["addrs[10..11] 2-Level<br/>addrs[12] 3-Level"]
  style C fill:#ffd4d4
```

**2-Level 이상을 쓴 파일을 지우면 그 블록들이 회수되지 않습니다.** 과제 범위를 Direct와 1-Level까지로 잡고 멈춘 부분이고, 아래 한계 항목에 그대로 적어 두었습니다.

---

## 🚀 시작 가이드

### Requirements

- GCC (i686-linux-gnu cross compiler)
- GNU Make
- QEMU (qemu-system-i386)

### Installation & Run

```bash
# 1. XV6 원본 소스 클론
$ git clone https://github.com/mit-pdos/xv6-public.git
$ cd xv6-public

# 2. Multi-Level File System 소스 클론 및 덮어쓰기
$ git clone https://github.com/jojaeyoung/OS-Project_MultiLevelFileSystem.git
$ cp OS-Project_MultiLevelFileSystem/srcs/* .

# 3. 빌드 및 실행
$ make qemu
```

### 테스트 실행 (XV6 쉘 내부)

```bash
# 종합 테스트 (5, 500, 5000, 50000 블록 파일 생성/읽기/삭제)
$ ssufs_test
```

---

## ⚠️ 알려진 한계

- **`itrunc()`가 2-Level · 3-Level 블록을 해제하지 않습니다.** Direct와 1-Level까지만 회수하므로 큰 파일을 지우면 블록이 누수됩니다.
- **이 저장소만으로는 빌드되지 않습니다.** `Makefile`의 UPROGS가 `_ssufs_test`를 요구하는데 `ssufs_test.c` 소스가 없습니다. 빌드 산출물(`.o` · `.asm` · `.sym`)만 커밋되어 있습니다.
- **`mkfs.c`는 멀티레벨을 모릅니다.** `iappend()`가 여전히 Direct + 단일 간접까지만 처리하므로, mkfs가 만드는 이미지 안의 파일은 최대 134블록입니다. 멀티레벨 인덱싱은 커널의 `bmap()`에서만 동작합니다.
- **`bmap()`이 매크로 대신 리터럴을 씁니다.** `6` · `4` · `10` · `2` · `12`가 하드코딩되어 있어 `NDIRECT`나 `NINODEBLOCKS`를 바꿔도 따라오지 않습니다.
- `sb.size` 방어 분기는 인덱스 블록 내부 엔트리에만 있고, `addrs[]` 최상위 슬롯과 Direct 블록에는 없습니다.

---

## 🛠️ Stacks

### Environment

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)

### Development

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![XV6](https://img.shields.io/badge/XV6-000000?style=for-the-badge&logo=mit&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-333333?style=for-the-badge&logo=gnu&logoColor=white)

### Config

![Makefile](https://img.shields.io/badge/Makefile-064F8C?style=for-the-badge&logo=gnu&logoColor=white)

---

## ⭐ 주요 기능

### 1. Multi-Level 블록 인덱싱 (bmap)

- **Direct Block (addrs[0] ~ addrs[5])** — 6개의 직접 블록 포인터로 데이터 블록 직접 참조
- **1-Level Indirect Block (addrs[6] ~ addrs[9])** — 4개의 간접 블록 포인터, 각 128개의 데이터 블록 참조
- **2-Level Indirect Block (addrs[10] ~ addrs[11])** — 2개의 이중 간접 블록 포인터, 각 128×128개의 데이터 블록 참조
- **3-Level Indirect Block (addrs[12])** — 1개의 삼중 간접 블록 포인터, 128×128×128개의 데이터 블록 참조

### 2. 대용량 파일 시스템 지원

- `params.h`의 `FSSIZE`를 **1,000 → 2,500,000**으로 확장
- 최대 파일 블록 수: **2,130,438개** (약 1GB)
- 계산: 6 + 128×4 + 128×128×2 + 128×128×128 = 2,130,438

### 3. inode 구조 재설계

- 기존: `addrs[NDIRECT+1]` (direct 12개 + indirect 1개)
- 변경: `addrs[NDIRECT + NINODEBLOCKS + NNINODEBLOCKS + 1]` (direct 6개 + 1-level 4개 + 2-level 2개 + 3-level 1개)

### 4. 블록 해제 (itrunc) 수정

- Direct 블록(0~5) 해제
- 1-Level Indirect 블록(6~9) 해제: 인덱스 블록 내 모든 데이터 블록 해제 후 인덱스 블록 해제

---

## 🏗️ 아키텍쳐

### inode 구조체

inode는 파일(일반 파일 + 디렉토리)의 메타데이터를 저장하는 구조체로, 파일의 실제 데이터 위치를 가리키는 **인덱스** 역할을 한다.

#### 디스크 상의 `struct dinode`

파일 시스템의 일부로 디스크에 영속적으로 저장되는 구조체이다. 파일 하나당 하나의 `dinode`가 할당되며, 파일의 모든 속성 정보를 담고 있다.

```c
// 기존 XV6 On-disk inode structure
struct dinode {
  short type;             // File type (0:미사용, T_FILE, T_DIR, T_DEV)
  short major;            // Major device number (T_DEV only)
  short minor;            // Minor device number (T_DEV only)
  short nlink;            // Number of links to inode in file system
  uint size;              // Size of file (bytes)
  uint addrs[NDIRECT+1];  // Data block addresses (직접12 + 간접1 = 13개)
};
```

| 필드 | 설명 |
|:---|:---|
| `type` | 파일 종류 — `0`(미할당), `T_FILE`(일반 파일), `T_DIR`(디렉토리), `T_DEV`(장치 파일) |
| `major`, `minor` | `T_DEV`인 경우에만 사용. 주/부 장치 번호로 장치 드라이버와의 연결을 결정 |
| `nlink` | 이 inode를 가리키는 하드 링크 개수. 0이 되면 데이터 블록과 inode가 해제됨 |
| `size` | 파일 크기 (bytes) |
| `addrs[]` | 파일 데이터가 저장된 디스크 블록의 주소 배열 |

#### 메모리 상의 `struct inode`

커널이 파일 시스템을 운영하는 동안 디스크의 `dinode`를 직접 사용하지 않고, 이를 메모리로 읽어와 `struct inode`에 담아 사용한다. `dinode`의 정보에 더해 커널이 inode를 관리하는 데 필요한 추가 정보를 포함한다.

```c
// 기존 XV6 In-memory copy of an inode
struct inode {
  uint dev;               // 해당 inode가 속한 장치 번호
  uint inum;              // inode 고유 번호 (파일 시스템 내 식별자)
  int ref;                // 커널 내부 참조 횟수 (0이 되면 캐시에서 해제 가능)
  struct sleeplock lock;  // 동시 접근 방지를 위한 슬립 락
  int valid;              // 디스크에서 성공적으로 읽혀진 유효 상태 플래그

  // --- 이하 dinode의 복사본 ---
  short type;
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+1];
};
```

#### inode 동작 방식

```
파일 열기/접근 요청
  → inum으로 디스크 inode 영역에서 dinode 탐색
  → 메모리 inode 캐시(icache)의 struct inode로 복사
  → ref 카운트 증가 + lock으로 동시성 제어
  → addrs[] 배열 참조하여 실제 데이터 블록 접근
  → 파일 닫힘 시 ref 카운트 감소
  → nlink == 0 && ref == 0 이면 디스크 블록 + inode 완전 해제
```

---

### Direct / Indirect 블록

`addrs[]` 배열은 파일 데이터 블록에 접근하는 방식을 정의한다.

#### 직접 블록 (Direct Blocks)

파일의 시작 부분에 해당하는 데이터 블록들을 inode에서 **직접** 가리키는 방식이다.

```
┌──────────────┐          ┌──────────┐
│  addrs[0]    │─────────→│  data    │  ← disk I/O 1회로 즉시 접근
│  addrs[1]    │─────────→│  data    │
│     ...      │          │  ...     │
│  addrs[11]   │─────────→│  data    │
└──────────────┘          └──────────┘
```

- 기존 XV6: `addrs[0] ~ addrs[11]` = **12개** 직접 블록
- 접근 속도가 가장 빠름 (추가 disk I/O 불필요)
- 용량: 12 × 512B = **6,144B ≈ 6KB**

#### 단일 간접 블록 (Singly Indirect Block)

파일 크기가 직접 블록의 범위를 초과하면, 한 단계의 주소 참조를 더 거치는 방식이다.

```
┌──────────────┐          ┌──────────────┐          ┌──────────┐
│  addrs[12]   │─────────→│ 간접 블록      │          │          │
│              │          │  addr[0]     │─────────→│  data    │
│              │          │  addr[1]     │─────────→│  data    │
│              │          │     ...      │          │  ...     │
│              │          │  addr[127]   │─────────→│  data    │
└──────────────┘          └──────────────┘          └──────────┘
```

- `addrs[12]`는 데이터 블록을 직접 가리키지 않고, **데이터 블록 주소 목록을 담은 블록**(간접 블록)의 주소를 저장
- 간접 블록 하나에 저장 가능한 주소: 512B / 4B = **128개**
- 추가 용량: 128 × 512B = **65,536B ≈ 64KB**
- 기존 XV6 최대 파일 크기: (12 + 128) × 512B = **71,680B ≈ 70KB**

---

### Multi-Level 인덱싱 — 기존의 한계와 해결

기존 XV6의 직접 블록(12개) + 단일 간접 블록(1개) 구조로는 **최대 약 70KB** 파일만 지원 가능하다. inode 크기를 일정하게 유지하면서도 대용량 파일을 지원하기 위해, 간접 블록을 **계층적으로 확장**하는 Multi-Level 인덱싱 구조를 적용한다.

#### 기존 vs 변경 비교

```
┌─────────────────────────────────────────────────────────┐
│              기존 XV6 파일 시스템 (약 70KB)                │
├─────────────────────────────────────────────────────────┤
│ addrs[0]  ~ addrs[11]  → Direct Block (12개)             │
│ addrs[12]              → 1-Level Indirect Block (1개)    │
│                          └→ 128개 데이터 블록              │
│ 최대 파일 크기: (12 + 128) × 512B = 71,680B ≈ 70KB       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│           Multi-Level 파일 시스템 (약 1GB)                │
├─────────────────────────────────────────────────────────┤
│ addrs[0]  ~ addrs[5]   → Direct Block (6개)              │
│                          └→ 6개 데이터 블록                │
│ addrs[6]  ~ addrs[9]   → 1-Level Indirect (4개)          │
│                          └→ 4 × 128 = 512개 데이터 블록    │
│ addrs[10] ~ addrs[11]  → 2-Level Indirect (2개)          │
│                          └→ 2 × 128² = 32,768개 데이터 블록│
│ addrs[12]              → 3-Level Indirect (1개)          │
│                          └→ 128³ = 2,097,152개 데이터 블록  │
│ 최대 파일 크기: 2,130,438 × 512B ≈ 1GB                    │
└─────────────────────────────────────────────────────────┘
```

#### 변경된 inode 블록 포인터 구조

```
┌─────────────┐
│    ...      │
│   type      │
│   major     │
│   minor     │
│   nlink     │
│   size      │
├─────────────┤          ┌──────────┐
│  addrs[0]   │─────────→│  data    │  Direct
│    ...      │          └──────────┘
│  addrs[5]   │─────────→│  data    │
├─────────────┤          ├──────────┤     ┌──────────┐
│  addrs[6]   │─────────→│ addr 1   │────→│  data    │  1-Level Indirect
│    ...      │          │  ...     │     └──────────┘
│  addrs[9]   │          │ addr 128 │────→│  data    │
├─────────────┤          ├──────────┤     ┌──────────┐     ┌──────────┐
│  addrs[10]  │─────────→│ addr 1   │────→│ addr 1   │────→│  data    │  2-Level Indirect
│  addrs[11]  │          │  ...     │     │  ...     │     └──────────┘
│             │          │ addr 128 │     │ addr 128 │────→│  data    │
├─────────────┤          ├──────────┤     ├──────────┤     ┌──────────┐
│  addrs[12]  │─────────→│ addr 1   │────→│ addr 1   │────→│ addr 1   │────→│ data │  3-Level Indirect
│             │          │  ...     │     │  ...     │     │  ...     │     └──────┘
│             │          │ addr 128 │     │ addr 128 │     │ addr 128 │────→│ data │
└─────────────┘          └──────────┘     └──────────┘     └──────────┘     └──────┘
```

---

### Block Mapping (블록 매핑)

블록 매핑은 프로그램이 요청하는 **논리적 블록 번호(LBN)**를 inode의 포인터 구조를 통해 **물리적 블록 번호(PBN)**로 변환하는 과정이다. `bmap()` 함수가 이 역할을 담당한다.

#### bmap() 동작 흐름

```
┌─────────────────────────────────────────────────────────┐
│                   bmap(ip, bn) 호출 흐름                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│ 1단계: Direct Block (bn < 6)                              │
│   → addrs[bn]에서 PBN 직접 반환                            │
│   → disk I/O: 0회 추가                                    │
│                                                          │
│ 2단계: 1-Level Indirect (bn < 518)                        │
│   → addrs_idx = (bn-6) / 128 + 6                         │
│   → level1_idx = (bn-6) % 128                            │
│   → addrs[addrs_idx] → index_block[level1_idx]에서 PBN    │
│   → disk I/O: 1회 추가                                    │
│                                                          │
│ 3단계: 2-Level Indirect (bn < 33,286)                     │
│   → addrs_idx = (bn-518) / 128² + 10                     │
│   → L1_idx = ((bn-518) % 128²) / 128                     │
│   → L2_idx = (bn-518) % 128                              │
│   → addrs[addrs_idx] → L1_block → L2_block에서 PBN       │
│   → disk I/O: 2회 추가                                    │
│                                                          │
│ 4단계: 3-Level Indirect (bn < 2,130,438)                  │
│   → L1_idx = (bn-33,286) / 128²                          │
│   → L2_idx = ((bn-33,286) % 128²) / 128                  │
│   → L3_idx = (bn-33,286) % 128                           │
│   → addrs[12] → L1_block → L2_block → L3_block에서 PBN   │
│   → disk I/O: 3회 추가                                    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

#### 매핑 알고리즘 핵심 원리

각 단계에서 LBN은 해당 레벨의 시작 오프셋을 빼서 **내부 배열 인덱스**로 변환된다. 이중/삼중 간접의 경우 나눗셈과 나머지 연산으로 각 레벨의 인덱스를 계산하여, 단계적으로 포인터를 추적해 최종 PBN을 찾아낸다.

| 범위 | 레벨 | LBN 범위 | 추가 disk I/O |
|:---|:---|:---:|:---:|
| Direct | 직접 | 0 ~ 5 | 0회 |
| 1-Level | 단일 간접 | 6 ~ 517 | 1회 |
| 2-Level | 이중 간접 | 518 ~ 33,285 | 2회 |
| 3-Level | 삼중 간접 | 33,286 ~ 2,130,437 | 3회 |

---

### 핵심 상수 정의

| 상수 | 값 | 설명 |
|:---|:---:|:---|
| `NDIRECT` | 6 | 직접 블록 포인터 수 |
| `NINODEBLOCKS` | 4 | 1-Level 간접 블록 포인터 수 |
| `NNINODEBLOCKS` | 2 | 2-Level 간접 블록 포인터 수 |
| `NINDIRECT` | 128 | 간접 블록당 엔트리 수 (BSIZE/sizeof(uint)) |
| `NNINDIRECT` | 16,384 | 2-Level 간접 블록당 총 엔트리 수 (128²) |
| `NNNINDIRECT` | 2,097,152 | 3-Level 간접 블록당 총 엔트리 수 (128³) |
| `MAXFILE` | 2,130,438 | 최대 파일 블록 수 |
| `BSIZE` | 512 | 블록 크기 (bytes) |
| `FSSIZE` | 2,500,000 | 파일 시스템 전체 블록 수 |

### 변경된 데이터 구조

#### On-disk inode 구조체 (`fs.h`)

```c
// 기존 XV6
#define NDIRECT 12
#define MAXFILE (NDIRECT + NINDIRECT)  // 12 + 128 = 140블록 (≈70KB)
struct dinode {
  ...
  uint addrs[NDIRECT+1];              // 13개 (직접12 + 간접1)
};

// ────────────────────────────────────────

// 변경 후 (Multi-Level)
#define NDIRECT 6
#define NINDIRECT (BSIZE / sizeof(uint))                       // 128
#define NNINDIRECT (NINDIRECT * NINDIRECT)                      // 16,384
#define NNNINDIRECT (NINDIRECT * NINDIRECT * NINDIRECT)         // 2,097,152
#define NINODEBLOCKS 4
#define NNINODEBLOCKS 2
#define MAXFILE (NDIRECT + NINODEBLOCKS*NINDIRECT + NNINODEBLOCKS*NNINDIRECT + NNNINDIRECT)
                                                                // 2,130,438블록 (≈1GB)
struct dinode {
  ...
  uint addrs[NDIRECT + NINODEBLOCKS + NNINODEBLOCKS + 1];      // 13개 (6+4+2+1)
};
```

#### In-memory inode 구조체 (`file.h`)

```c
// 변경 후 — addrs 배열 크기를 dinode과 동일하게 변경
struct inode {
  uint dev;               // 장치 번호
  uint inum;              // inode 고유 번호
  int ref;                // 커널 내부 참조 횟수
  struct sleeplock lock;  // 동시 접근 방지 슬립 락
  int valid;              // 디스크 읽기 완료 플래그

  short type;
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT + NINODEBLOCKS + NNINODEBLOCKS + 1];  // 기존 NDIRECT+1에서 변경
};
```

### 디렉토리 구조

```
OS-Project_MultiLevelFileSystem/
├── README.md
└── srcs/
    ├── Makefile           # 빌드 설정 (FSSIZE 확장, 테스트 바이너리 등록)
    ├── fs.h               # 파일 시스템 헤더 (NDIRECT, NINODEBLOCKS 등 상수 재정의)
    ├── fs.c               # 핵심 로직 (bmap 재설계, itrunc 수정)
    ├── file.h             # inode 구조체 (addrs 배열 크기 변경)
    ├── param.h            # 시스템 파라미터 (FSSIZE 2500000으로 확장)
    ├── mkfs.c             # 파일 시스템 이미지 생성
    ├── ssufs_test.c       # 종합 테스트 (4단계 블록 크기 테스트)
    └── ... (XV6 기본 소스 파일)
```

### 수정 파일 역할 관계

| 파일 | 역할 | 핵심 변경 사항 |
|:---|:---|:---|
| `fs.h` | 데이터 구조 | `NDIRECT=6`, `NINODEBLOCKS=4`, `NNINODEBLOCKS=2` 상수 정의, `dinode` 구조체 `addrs` 배열 재설계, `MAXFILE` 수식 변경 |
| `fs.c` | 파일 시스템 핵심 | `bmap()` 4단계 인덱싱 로직 구현, `itrunc()` 다단계 블록 해제 처리 |
| `file.h` | In-memory inode | `struct inode`의 `addrs` 배열 크기를 `dinode`와 동일하게 변경 |
| `param.h` | 시스템 파라미터 | `FSSIZE` 1000 → 2500000으로 확장 |
| `mkfs.c` | FS 이미지 생성 | 코드 변경 없음. 바뀐 `param.h`·`fs.h`를 그대로 상속받아 FSSIZE·MAXFILE만 따라간다 |
| `ssufs_test.c` | 테스트 프로그램 | 5/500/5000/50000 블록 단위 파일 CRUD 테스트 |
| `Makefile` | 빌드 설정 | `_ssufs_test` UPROGS에 등록 |

---

## 🧪 테스트

`ssufs_test` 프로그램은 다음 4가지 시나리오를 자동으로 검증합니다:

| 번호 | 테스트 내용 | 블록 수 | 파일 크기 | 검증 항목 |
|:---:|:---|:---:|:---:|:---|
| 1 | Direct 블록 범위 파일 | 5 | ~2.5KB | Direct 블록 정상 동작 |
| 2 | 1-Level Indirect 범위 파일 | 500 | ~250KB | 1-Level 간접 블록 정상 동작 |
| 3 | 2-Level Indirect 범위 파일 | 5,000 | ~2.5MB | 2-Level 간접 블록 정상 동작 |
| 4 | 3-Level Indirect 범위 파일 | 50,000 | ~25MB | 3-Level 간접 블록 정상 동작 |

각 테스트는 **파일 생성 → 데이터 쓰기 → 파일 닫기 → 파일 열기 → 데이터 읽기 → 파일 삭제 → 삭제 확인** 순서로 진행됩니다.

```bash
# XV6 쉘에서 실행
$ ssufs_test
```

### 테스트 실행 결과 (예시)

```
$ ssufs_test
### test1 start
create and write 5 blocks...       ok
close file descriptor...            ok
open and read file...               ok
unlink file1...                     ok
open file1 again...                 failed
### test1 passed...

### test2 start
create and write 500 blocks...     ok
close file descriptor...            ok
open and read file...               ok
unlink file2...                     ok
open file2 again...                 failed
### test2 passed...

### test3 start
create and write 5000 blocks...    ok
close file descriptor...            ok
open and read file...               ok
unlink file3...                     ok
open file3 again...                 failed
### test3 passed...

### test4 start
create and write 50000 blocks...   ok
close file descriptor...            ok
open and read file...               ok
unlink file4...                     ok
open file4 again...                 failed
### test4 passed...
```
