# Network Policy ve Kubernetes/OpenShift’te Kullanımı

## 1. Giriş

Kubernetes ve OpenShift ortamlarında, pod’lar varsayılan olarak aynı namespace içinde birbirleriyle ve bazı durumlarda dış dünyayla iletişim kurabilirler. Bu durum, güvenlik açısından bazı senaryolarda problem oluşturabilir.

**Network Policy**, bir namespace veya pod grubu üzerinde trafiği kontrol etmek için kullanılan Kubernetes kaynak türüdür. Network Policy ile hangi pod’un hangi pod’a veya dış ağa erişebileceği belirlenir.

> Önemli: Network Policy yalnızca destekleyen network plugin’lerde (Calico, OpenShift SDN, Cilium vb.) çalışır.

---

## 2. Network Policy Kavramları

* **Pod Selector:** Hangi pod’ların politikadan etkileneceğini belirler.
* **Ingress:** Pod’a gelen trafiği kontrol eder.
* **Egress:** Pod’dan çıkan trafiği kontrol eder.
* **Policy Types:** `Ingress`, `Egress`, veya her ikisi.
* **Namespace Selector:** Diğer namespace’lerdeki pod’lara erişimi kontrol eder.

Örnek bir senaryo:

* Namespace `dev` içindeki pod’lar, yalnızca `backend` pod’una erişebilsin.
* Dış dünyaya çıkış kısıtlı olsun.

---

## 3. Örnek Network Policy YAML

### Ingress İzinli Örnek

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend
  namespace: dev
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 80
```

Bu policy şunları yapar:

* `frontend` etiketli pod’lar yalnızca `backend` pod’larından gelen TCP 80 trafiğini kabul eder.
* Diğer tüm pod’lardan gelen trafik reddedilir.

---

### Egress Örneği

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-egress
  namespace: dev
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress: []
```

Bu policy ile:

* `dev` namespace’indeki tüm pod’lar dışarıya çıkamaz.
* Özel izinler eklenmediği sürece internete erişim tamamen bloklanır.

---

## 4. Namespace Bazlı Örnek

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-aaa-namespace
  namespace: prep
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: aaa
```

* `prep` namespace’inde tüm pod’lar yalnızca `aaa` namespace’indeki pod’lardan trafik alabilir.
* Diğer namespace’lerden gelen istekler reddedilir.

---

## 5. Pod Erişimini Test Etme

1. Pod’a bash ile bağlan:

```bash
kubectl exec -it frontend-pod -- /bin/bash
```

2. Başka bir pod’a erişimi test et:

```bash
curl http://backend:80
```

* Eğer izin yoksa `connection refused` veya `timeout` alırsın.

3. DNS ile test ederken dikkat:

* Network Policy, pod IP’leri üzerinden çalışır.
* Servis isimlerini kullanırken DNS çözümlemesi plugin tarafından desteklenmelidir.

---

## 6. Özet

* Network Policy, Kubernetes/OpenShift ortamlarında pod’lar arası iletişimi kontrol etmek için kritik bir güvenlik aracıdır.
* Ingress ve Egress kuralları ile esnek trafik yönetimi sağlar.
* Namespace ve pod selector ile çok detaylı erişim izinleri verilebilir.
* Testler her zaman hem IP hem de DNS üzerinden yapılmalıdır.
