## Cilium이 보여주는 것

Cilium은 리눅스 커널의 eBPF를 기반으로 해서 네트워크 패킷과 플로우를 직접 추적할 수 있다.  
정책이 어떻게 적용되는지, 패킷이 왜 드롭됐는지 같은 보안 관점에서의 가시성이 강하다.  

대표적인 메트릭은 다음과 같다 ([공식 문서](https://docs.cilium.io/en/stable/observability/metrics/)):

- `cilium_forward_count_total`, `cilium_forward_bytes_total` → INGRESS/EGRESS 단위 트래픽량  
- `cilium_drop_count_total{reason}` → 패킷 드롭 원인(정책, 인증, CT 등)  
- `cilium_policy_verdict_total{verdict}` → 정책 허용(ALLOW) / 거부(DENY) 이벤트  
- `cilium_endpoint_state{state}` → 엔드포인트(Pod) 상태  
- `hubble_flows_processed_total` → Hubble이 관찰한 네트워크 플로우  
- `hubble_dns_queries_total`, `hubble_dns_responses_total` → DNS 요청/응답  
- `hubble_http_request_duration_seconds_bucket` → HTTP/gRPC 요청 지연  

**Cilium은 네트워크 정책·보안과 L3~L4, 일부 L7 관찰에 강하다.**  

---

## Istio가 보여주는 것

Istio는 Envoy 프록시를 통해 L7 트래픽을 세밀하게 관찰한다.  
서비스 호출이 얼마나 빠르고, 얼마나 실패했는지, 얼마나 많은 데이터를 주고받았는지를 확인할 수 있다.  

대표적인 메트릭은 다음과 같다 ([Istio Standard Metrics](https://istio.io/latest/docs/reference/config/metrics/)):

- `istio_requests_total` → 서비스 간 요청 수  
- `istio_request_duration_milliseconds` → 요청 지연 (히스토그램, p50/p90/p99 분석 가능)  
- `istio_request_bytes`, `istio_response_bytes` → 요청/응답 바이트 크기  
- `istio_request_messages_total`, `istio_response_messages_total` → gRPC 메시지 송수신  
- `istio_tcp_sent_bytes_total`, `istio_tcp_received_bytes_total` → TCP 트래픽  
- `istio_tcp_connections_opened_total`, `istio_tcp_connections_closed_total` → TCP 연결 상태  
- `istio_authentication_handshakes_total` → mTLS 핸드셰이크 수  
- `istio_agent_workload_cert_expiry_seconds` → 인증서 만료까지 남은 시간  

**Istio는 서비스 레벨 성능·품질과 보안(mTLS)에 특화돼 있다.**  

---

## 두 시스템을 비교해보면

| 범주     | Cilium (v1.18 기준)                                   | Istio (latest LTS 기준)                                 |
|----------|------------------------------------------------------|---------------------------------------------------------|
| 트래픽량 | `cilium_forward_*`, `hubble_flows_processed_total`   | `istio_requests_total`, `istio_request_bytes`           |
| 오류/드롭 | `cilium_drop_count_total{reason}`                    | `istio_requests_total{response_code=4xx/5xx}`           |
| 지연     | `hubble_http_request_duration_seconds_bucket`        | `istio_request_duration_milliseconds`                   |
| 보안     | `cilium_policy_verdict_total`                        | `istio_authentication_handshakes_total`, `istio_agent_workload_cert_expiry_seconds` |
| 상태     | `cilium_endpoint_state`                              | `istio_tcp_connections_*`                               |
| DNS      | `hubble_dns_queries_total`, `hubble_dns_responses_total` | (기본 없음)                                            |
