# TimeTracking

## Overview

### Available Operations

* [getCompaniesCompanyUuidTimeTrackingBreakPolicies](#getcompaniescompanyuuidtimetrackingbreakpolicies) - Get all break policies for a company
* [postCompaniesCompanyUuidTimeTrackingBreakPolicies](#postcompaniescompanyuuidtimetrackingbreakpolicies) - Create a break policy
* [getTimeTrackingBreakPoliciesBreakPolicyUuid](#gettimetrackingbreakpoliciesbreakpolicyuuid) - Get a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuid](#puttimetrackingbreakpoliciesbreakpolicyuuid) - Update a break policy
* [deleteTimeTrackingBreakPoliciesBreakPolicyUuid](#deletetimetrackingbreakpoliciesbreakpolicyuuid) - Delete a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees](#puttimetrackingbreakpoliciesbreakpolicyuuidassignemployees) - Assign employees to a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees](#puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployees) - Remove employees from a break policy
* [getCompaniesCompanyUuidTimeTrackingOvertimePolicies](#getcompaniescompanyuuidtimetrackingovertimepolicies) - Get all overtime policies for a company
* [postCompaniesCompanyUuidTimeTrackingOvertimePolicies](#postcompaniescompanyuuidtimetrackingovertimepolicies) - Create an overtime policy
* [getTimeTrackingOvertimePoliciesOvertimePolicyUuid](#gettimetrackingovertimepoliciesovertimepolicyuuid) - Get an overtime policy
* [putTimeTrackingOvertimePoliciesOvertimePolicyUuid](#puttimetrackingovertimepoliciesovertimepolicyuuid) - Update an overtime policy
* [deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid](#deletetimetrackingovertimepoliciesovertimepolicyuuid) - Delete an overtime policy
* [putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees](#puttimetrackingovertimepoliciesovertimepolicyuuidassignemployees) - Assign employees to an overtime policy

## getCompaniesCompanyUuidTimeTrackingBreakPolicies

Fetch all of a company's break policies.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="java" operationID="get-companies-company_uuid-time_tracking-break_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.NotFoundErrorObject;
import com.gusto.embedded_api_v_2025_11_15.models.errors.UnprocessableEntityError;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest req = GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest.builder()
                .companyUuid("<id>")
                .build();

        GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse res = sdk.timeTracking().getCompaniesCompanyUuidTimeTrackingBreakPolicies()
                .request(req)
                .call();

        if (res.breakPolicyList().isPresent()) {
            System.out.println(res.breakPolicyList().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                     | Type                                                                                                                                          | Required                                                                                                                                      | Description                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                     | [GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest](../../models/operations/GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest.md) | :heavy_check_mark:                                                                                                                            | The request object to use for the request.                                                                                                    |

### Response

**[GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse](../../models/operations/GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## postCompaniesCompanyUuidTimeTrackingBreakPolicies

Create a break policy for a company.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="post-companies-company_uuid-time_tracking-break_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.*;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse res = sdk.timeTracking().postCompaniesCompanyUuidTimeTrackingBreakPolicies()
                .xGustoAPIVersion(PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .companyUuid("<id>")
                .breakPolicyCreateBody(BreakPolicyCreateBody.builder()
                    .name("<value>")
                    .rules(List.of(
                        Rules.builder()
                            .breakType(BreakPolicyCreateBodyBreakType.REST)
                            .isPaid(false)
                            .breakDurationInMinutes(792617L)
                            .forHoursWorkedInMinutes(611042L)
                            .build()))
                    .build())
                .call();

        if (res.breakPolicy().isPresent()) {
            System.out.println(res.breakPolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion>](../../models/operations/PostCompaniesCompanyUuidTimeTrackingBreakPoliciesHeaderXGustoAPIVersion.md)                                     | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `companyUuid`                                                                                                                                                                                                                | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | The UUID of the company                                                                                                                                                                                                      |
| `breakPolicyCreateBody`                                                                                                                                                                                                      | [BreakPolicyCreateBody](../../models/components/BreakPolicyCreateBody.md)                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse](../../models/operations/PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## getTimeTrackingBreakPoliciesBreakPolicyUuid

Fetch a break policy.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="java" operationID="get-time_tracking-break_policies-break_policy_uuid" method="get" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.NotFoundErrorObject;
import com.gusto.embedded_api_v_2025_11_15.models.errors.UnprocessableEntityError;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse res = sdk.timeTracking().getTimeTrackingBreakPoliciesBreakPolicyUuid()
                .xGustoAPIVersion(GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .breakPolicyUuid("<id>")
                .call();

        if (res.breakPolicy().isPresent()) {
            System.out.println(res.breakPolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion>](../../models/operations/GetTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.md)                                                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `effectiveDate`                                                                                                                                                                                                              | [LocalDate](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html)                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                                           | ISO 8601 date. Returns the version of the break policy in effect on that date, with the employees assigned on that date. Returns 404 if the policy did not exist on that date.                                               |

### Response

**[GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## putTimeTrackingBreakPoliciesBreakPolicyUuid

Replace a break policy's name, `pay_premium` setting, and rules. Send every rule the policy should keep: existing rules left out of `rules` are deleted. The jurisdiction can't be changed. Changes take effect today.

Deleting a rule fails if an employee on the policy has recorded a break under it today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="put-time_tracking-break_policies-break_policy_uuid" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.BreakPolicyUpdateBody;
import com.gusto.embedded_api_v_2025_11_15.models.components.BreakPolicyUpdateBodyRules;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse res = sdk.timeTracking().putTimeTrackingBreakPoliciesBreakPolicyUuid()
                .xGustoAPIVersion(PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .breakPolicyUuid("<id>")
                .breakPolicyUpdateBody(BreakPolicyUpdateBody.builder()
                    .version("56d00c178bc7393b2a206ed6a86afcb4")
                    .name("<value>")
                    .rules(List.of(
                        BreakPolicyUpdateBodyRules.builder()
                            .isPaid(false)
                            .breakDurationInMinutes(53672L)
                            .forHoursWorkedInMinutes(293847L)
                            .build()))
                    .build())
                .call();

        if (res.breakPolicy().isPresent()) {
            System.out.println(res.breakPolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion>](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.md)                                                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `breakPolicyUpdateBody`                                                                                                                                                                                                      | [BreakPolicyUpdateBody](../../models/components/BreakPolicyUpdateBody.md)                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## deleteTimeTrackingBreakPoliciesBreakPolicyUuid

Delete a break policy. Employees assigned to it are removed from it.

Fails if an employee on the policy has recorded a break under one of its rules today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-time_tracking-break_policies-break_policy_uuid" method="delete" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse res = sdk.timeTracking().deleteTimeTrackingBreakPoliciesBreakPolicyUuid()
                .xGustoAPIVersion(DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .breakPolicyUuid("<id>")
                .version("<value>")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion>](../../models/operations/DeleteTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion.md)                                           | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `version`                                                                                                                                                                                                                    | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field.                                                            |

### Response

**[DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees

Assign employees to a break policy. An employee already on a different break policy is moved to this one. Employees already on this policy who are not in the request stay assigned.

Fails if an employee has already recorded a break today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="put-time_tracking-break_policies-break_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/assign_employees" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.BreakPolicyEmployeesBody;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse res = sdk.timeTracking().putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees()
                .xGustoAPIVersion(PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .breakPolicyUuid("<id>")
                .breakPolicyEmployeesBody(BreakPolicyEmployeesBody.builder()
                    .version("56d00c178bc7393b2a206ed6a86afcb4")
                    .employees(List.of())
                    .build())
                .call();

        if (res.breakPolicy().isPresent()) {
            System.out.println(res.breakPolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion>](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesHeaderXGustoAPIVersion.md)                   | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `breakPolicyEmployeesBody`                                                                                                                                                                                                   | [BreakPolicyEmployeesBody](../../models/components/BreakPolicyEmployeesBody.md)                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees

Remove employees from a break policy. Employees who aren't on the policy are ignored.

Fails if an employee has recorded a break under the policy today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="put-time_tracking-break_policies-break_policy_uuid-remove_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/remove_employees" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.BreakPolicyEmployeesBody;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse res = sdk.timeTracking().putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees()
                .xGustoAPIVersion(PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .breakPolicyUuid("<id>")
                .breakPolicyEmployeesBody(BreakPolicyEmployeesBody.builder()
                    .version("56d00c178bc7393b2a206ed6a86afcb4")
                    .employees(List.of())
                    .build())
                .call();

        if (res.breakPolicy().isPresent()) {
            System.out.println(res.breakPolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion>](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesHeaderXGustoAPIVersion.md)                   | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `breakPolicyEmployeesBody`                                                                                                                                                                                                   | [BreakPolicyEmployeesBody](../../models/components/BreakPolicyEmployeesBody.md)                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse](../../models/operations/PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## getCompaniesCompanyUuidTimeTrackingOvertimePolicies

Fetch all of a company's overtime policies.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="java" operationID="get-companies-company_uuid-time_tracking-overtime_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.NotFoundErrorObject;
import com.gusto.embedded_api_v_2025_11_15.models.errors.UnprocessableEntityError;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest req = GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest.builder()
                .companyUuid("<id>")
                .build();

        GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse res = sdk.timeTracking().getCompaniesCompanyUuidTimeTrackingOvertimePolicies()
                .request(req)
                .call();

        if (res.overtimePolicyList().isPresent()) {
            System.out.println(res.overtimePolicyList().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                           | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                           | [GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest](../../models/operations/GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest.md) | :heavy_check_mark:                                                                                                                                  | The request object to use for the request.                                                                                                          |

### Response

**[GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse](../../models/operations/GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## postCompaniesCompanyUuidTimeTrackingOvertimePolicies

Create an overtime policy for a company.

### Prerequisites
The company must have a pay schedule.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="post-companies-company_uuid-time_tracking-overtime_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.OvertimePolicyCreateBody;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse res = sdk.timeTracking().postCompaniesCompanyUuidTimeTrackingOvertimePolicies()
                .xGustoAPIVersion(PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .companyUuid("<id>")
                .overtimePolicyCreateBody(OvertimePolicyCreateBody.builder()
                    .name("<value>")
                    .weeklyOvertimeHoursThreshold(137278L)
                    .build())
                .call();

        if (res.overtimePolicy().isPresent()) {
            System.out.println(res.overtimePolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion>](../../models/operations/PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesHeaderXGustoAPIVersion.md)                               | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `companyUuid`                                                                                                                                                                                                                | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | The UUID of the company                                                                                                                                                                                                      |
| `overtimePolicyCreateBody`                                                                                                                                                                                                   | [OvertimePolicyCreateBody](../../models/components/OvertimePolicyCreateBody.md)                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse](../../models/operations/PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## getTimeTrackingOvertimePoliciesOvertimePolicyUuid

Fetch an overtime policy.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="java" operationID="get-time_tracking-overtime_policies-overtime_policy_uuid" method="get" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.NotFoundErrorObject;
import com.gusto.embedded_api_v_2025_11_15.models.errors.UnprocessableEntityError;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse res = sdk.timeTracking().getTimeTrackingOvertimePoliciesOvertimePolicyUuid()
                .xGustoAPIVersion(GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .overtimePolicyUuid("<id>")
                .call();

        if (res.overtimePolicy().isPresent()) {
            System.out.println(res.overtimePolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion>](../../models/operations/GetTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.md)                                     | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `overtimePolicyUuid`                                                                                                                                                                                                         | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `effectiveDate`                                                                                                                                                                                                              | [LocalDate](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html)                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                                           | ISO 8601 date. Returns the version of the overtime policy in effect on that date, with the employees assigned on that date. Policies created after that date are returned with their earliest version.                       |

### Response

**[GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## putTimeTrackingOvertimePoliciesOvertimePolicyUuid

Update an overtime policy. Only the fields you send are changed.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.OvertimePolicyUpdateBody;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse res = sdk.timeTracking().putTimeTrackingOvertimePoliciesOvertimePolicyUuid()
                .xGustoAPIVersion(PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .overtimePolicyUuid("<id>")
                .overtimePolicyUpdateBody(OvertimePolicyUpdateBody.builder()
                    .version("56d00c178bc7393b2a206ed6a86afcb4")
                    .build())
                .call();

        if (res.overtimePolicy().isPresent()) {
            System.out.println(res.overtimePolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion>](../../models/operations/PutTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.md)                                     | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `overtimePolicyUuid`                                                                                                                                                                                                         | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `overtimePolicyUpdateBody`                                                                                                                                                                                                   | [OvertimePolicyUpdateBody](../../models/components/OvertimePolicyUpdateBody.md)                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid

Delete an overtime policy.

### Prerequisites
No employees can be assigned to the policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="delete-time_tracking-overtime_policies-overtime_policy_uuid" method="delete" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse res = sdk.timeTracking().deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid()
                .xGustoAPIVersion(DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .overtimePolicyUuid("<id>")
                .version("<value>")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion>](../../models/operations/DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidHeaderXGustoAPIVersion.md)                               | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `overtimePolicyUuid`                                                                                                                                                                                                         | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `version`                                                                                                                                                                                                                    | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field.                                                            |

### Response

**[DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees

Assign employees to an overtime policy. Employees already on the policy who are not in the request stay assigned. To take an employee off a policy, assign them to a different policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="java" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}/assign_employees" -->
```java
package hello.world;

import com.gusto.embedded_api_v_2025_11_15.GustoEmbedded;
import com.gusto.embedded_api_v_2025_11_15.models.components.OvertimePolicyAssignEmployeesBody;
import com.gusto.embedded_api_v_2025_11_15.models.errors.*;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion;
import com.gusto.embedded_api_v_2025_11_15.models.operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws NotFoundErrorObject, ConflictErrorObject, UnprocessableEntityError, Exception {

        GustoEmbedded sdk = GustoEmbedded.builder()
                .companyAccessAuth(System.getenv().getOrDefault("COMPANY_ACCESS_AUTH", ""))
            .build();

        PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse res = sdk.timeTracking().putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees()
                .xGustoAPIVersion(PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_FIVE_MINUS11_MINUS15)
                .overtimePolicyUuid("<id>")
                .overtimePolicyAssignEmployeesBody(OvertimePolicyAssignEmployeesBody.builder()
                    .version("56d00c178bc7393b2a206ed6a86afcb4")
                    .employees(List.of())
                    .build())
                .call();

        if (res.overtimePolicy().isPresent()) {
            System.out.println(res.overtimePolicy().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                                                                                                    | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [Optional\<PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion>](../../models/operations/PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion.md)       | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `overtimePolicyUuid`                                                                                                                                                                                                         | *String*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `overtimePolicyAssignEmployeesBody`                                                                                                                                                                                          | [OvertimePolicyAssignEmployeesBody](../../models/components/OvertimePolicyAssignEmployeesBody.md)                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |

### Response

**[PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse](../../models/operations/PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/NotFoundErrorObject      | 404                                    | application/json                       |
| models/errors/ConflictErrorObject      | 409                                    | application/json                       |
| models/errors/UnprocessableEntityError | 422                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |