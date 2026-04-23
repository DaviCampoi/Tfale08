# TF08 - Relatório da Caça ao Tesouro na AWS

## Aluno
- **Nome:** Davi Lucas Conteli Campoi
- **RA:** 6324300

---

## Evidências das Missões

### Missão 1: Explorando Zonas de Disponibilidade

![Missão 1](Print1.jpeg)

---

### Missão 2: Grupo Desenvolvedores com PowerUserAccess

![Missão 2](Print2.jpeg)

---

### Missão 3: JSON da política AdministratorAccess

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "NotAction": [
                "iam:*",
                "organizations:*",
                "account:*"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "account:GetAccountInformation",
                "account:GetGovCloudAccountInformation",
                "account:GetPrimaryEmail",
                "account:ListRegions",
                "iam:CreateServiceLinkedRole",
                "iam:DeleteServiceLinkedRole",
                "iam:ListRoles",
                "organizations:DescribeEffectivePolicy",
                "organizations:DescribeOrganization"
            ],
            "Resource": "*"
        }
    ]
}
```

---

### Missão 4: Simulação de Política IAM

![Missão 4](Print4.jpeg)
