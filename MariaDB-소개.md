# MariaDB
## MariaDB 개요
MySQL을 기반으로 한 오픈소스 RDBMS
- Initial release : 2009년
- License : GPL v2
- MariaDB Foundation : https://mariadb.org/
- MariaDB Corporation : https://mariadb.com/
- MariaDB 한국 사용자 모임 : https://www.facebook.com/groups/mariadbkorea

## DBEngines MariaDB
https://db-engines.com/en/system/MariaDB 
- MySQL 호환 open source RDBMS로 high availability(고가용성), security(보안), interoperability(상호운용성) 등의 기능과 더 좋은 성능을 제공합니다. MariaDB는  Columnar 스토리지 엔진인 ColumnStore와 Xpand 스토리지 엔진을 사용해서 분산(distributed) SQL을 지원합니다.
- MariaDB는 최신 SQL 및 JSON 지원, Oracle Database 호환성, 지속적인 가용성 및 포괄적인 보안을 제공하는 가장 강력한 오픈 소스 관계형 데이터베이스입니다.
- MariaDB는 표준 데이터베이스, 분산 SQL 데이터베이스 또는 데이터웨어 하우스로 배포 할 수 있습니다. 빠른 트랜잭션을위한 행(row)기반 스토리지 엔진과 확장 가능한 분석을 위한 컬럼(columnar) 스토리지 엔진를 통해 트랜잭션(OLTP), 분석(OLAP) 및 하이브리드 트랜잭션 / 분석 처리 (HTAP)를 지원합니다.
- MariaDB의 다양성은 다양한 워크로드에 최적화 된 다양한 스토리지 엔진(Storage Engine)을 갖춘 플러그 형 스토리지 엔진 아키텍처에서 비롯됩니다. 스토리지 엔진은 MariaDB Enterprise Server 및 MariaDB MaxScale과 함께 완전한 데이터베이스 솔루션인 MariaDB 플랫폼을 제공 합니다.
### MariaDB Xpand
MariaDB 용 분산 SQL 엔진으로 분산 트랜잭션, 테이블 및 인덱스를 통해 고성능의 읽기, 쓰기 및 스토리지 확장성을 제공합니다.
### MariaDB ColumnStore
MariaDB 용 컬럼(columnar) 스토리지 엔진으로, 대규모의 임시 분석을 위한 데이터웨어 하우스로 사용할 수 있습니다. 대규모 병렬 처리 및 객체 스토리지 (예 : Amazon S3)를 선택적으로 지원합니다.
### MariaDB MaxScale
MariaDB 용 데이터베이스 프록시(proxy)입니다. 물리적 데이터베이스 인프라를 추상화하여 개발자가 별도의 읽기 / 쓰기 연결을 사용하거나 로드 밸런싱(LB: Load Balancing)을 처리하는 것에 대해 걱정할 필요가 없으며 DBA는 프로덕션 애플리케이션을 중단하지 않고 복제본(Replica) / 노드를 추가하거나 업그레이드를 수행 할 수 있습니다.
### MariaDB Enterprise Server
고객에게 엔터프라이즈 신뢰성(enterprise reliability), 안정성(stability) 및 장기적인 지원을 제공하기 위해 만들어진 MariaDB의 강화 된 보안을 제공하는 버전입니다.
### MariaDB in the cloud (SkySQL)
MariaDB 엔지니어가 구축하고 지원하는 완전 관리형 DBaaS (Database-as-a-Service)이며 MariaDB 플랫폼의 모든 기능을 클라우드에서 제공하는 유일한 제품입니다. 버튼 클릭만으로 MariaDB는 모든 워크로드, 규모 및 클라우드에 배포 할 수 있습니다.
- 모든 클라우드 (Any Cloud) : Google Cloud Platform, Amazon Web Services 및 Microsoft Azure에 배포 (출시 예정)
- 모든 워크로드 (Any Wordload) : 트랜잭션, 분석 또는 하이브리드 트랜잭션 / 분석에서 선택
- 모든 규모 (Any Scale) : 최대 20 개의 노드가있는 복제, 클러스터 또는 분산 SQL 데이터베이스
### MariaDB 장점
MariaDB에는 다른 오픈 소스 관계형 데이터베이스에서 없는 많은 기능이 있습니다.
- Encryption at rest
- Point-in-time rollback
- Multi-master clustering
- Encryption at rest
- Sharding
- Table and log compression
- Temporal tables
- Oracle PL/SQL compatibility
- Columnar storage

MariaDB 플랫폼은 다른 오픈 소스 관계형 데이터베이스에서 비해서 아래와 같은 뛰어난 추가 기능을 제공합니다.
- ZIF (Zero Interruption Failover)는 기존 연결을 유지하고 진행중인 트랜잭션을 복구하며 실패한 쿼리를 재 시도하여 데이터베이스 인스턴스 오류를 애플리케이션에 완전히 투명(transparent)하게 만듭니다.
- HTAP (Hybrid Transactional / Analytical Processing)는 데이터를 행(row) 및 열(columnar) 형식으로 저장하므로 고객 대면 트랜잭션 애플리케이션이 거의 실시간 데이터에 대한 빠른 분석을 통합 할 수 있습니다.
- 분산(Distributed) SQL을 사용하면 요청시 무제한 확장이 가능하며 강력한 일관성(consistency)과 영역 인식(zonal awareness)을 통한 지속적인 가용성으로 초당 수백만 개의 트랜잭션을 처리 할 수 ​​있습니다.



