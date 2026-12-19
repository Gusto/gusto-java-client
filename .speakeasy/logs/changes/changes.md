## Java SDK Changes:
* `gustoembedded.payrolls.createOffCycle()`: 
  *  `requestBody.employeeUuids` **Changed** (Breaking ⚠️)
  * `response` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].customWithholdings` **Added**
    - `employeeCompensations[].fixedCompensations[].breakdowns` **Added**
    - `employeeCompensations[].hourlyCompensations[].breakdowns` **Added**
    - `employeeCompensations[].paidTimeOff[].approvedRequestHours` **Added**
    - `payPeriod.endDate` **Changed** (Breaking ⚠️)
    - `payPeriod.startDate` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
* `gustoembedded.jobsAndCompensations.createJob()`: `response` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.webhooks.verify()`: `response.subscriptionTypes[]` **Changed** (Breaking ⚠️)
    - `enum(timeOffRequest)` **Added** (Breaking ⚠️)
    - `enum(timeSheetsBatch)` **Added** (Breaking ⚠️)
* `gustoembedded.webhooks.updateSubscription()`: 
  * `requestBody.subscriptionTypes[]` **Changed**
    - `enum(timeOffRequest)` **Added**
    - `enum(timeSheetsBatch)` **Added**
  * `response.subscriptionTypes[]` **Changed** (Breaking ⚠️)
    - `enum(timeOffRequest)` **Added** (Breaking ⚠️)
    - `enum(timeSheetsBatch)` **Added** (Breaking ⚠️)
* `gustoembedded.webhooks.getSubscription()`: `response.subscriptionTypes[]` **Changed** (Breaking ⚠️)
    - `enum(timeOffRequest)` **Added** (Breaking ⚠️)
    - `enum(timeSheetsBatch)` **Added** (Breaking ⚠️)
* `gustoembedded.webhooks.createSubscription()`: 
  * `requestBody.subscriptionTypes[]` **Changed**
    - `enum(timeOffRequest)` **Added**
    - `enum(timeSheetsBatch)` **Added**
  * `response.subscriptionTypes[]` **Changed** (Breaking ⚠️)
    - `enum(timeOffRequest)` **Added** (Breaking ⚠️)
    - `enum(timeSheetsBatch)` **Added** (Breaking ⚠️)
* `gustoembedded.webhooks.listSubscriptions()`: `response.[].subscriptionTypes[]` **Changed** (Breaking ⚠️)
    - `enum(timeOffRequest)` **Added** (Breaking ⚠️)
    - `enum(timeSheetsBatch)` **Added** (Breaking ⚠️)
* `gustoembedded.peopleBatches.postV1CompaniesCompanyIdPeopleBatches()`: 
  *  `requestBody.batch[].bankAccounts[].name` **Changed** (Breaking ⚠️)
* `gustoembedded.paySchedules.getAll()`: `response.[]` **Changed** (Breaking ⚠️)
    - `autoPayrollEnablementBlockers` **Removed** (Breaking ⚠️)
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `workweekStartDay` **Added**
* `gustoembedded.historicalEmployees.update()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.payrolls.prepare()`: `response` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].customWithholdings` **Added**
    - `employeeCompensations[].fixedCompensations[].breakdowns` **Added**
    - `employeeCompensations[].hourlyCompensations[].breakdowns` **Added**
    - `employeeCompensations[].paidTimeOff[].approvedRequestHours` **Added**
    - `payPeriod.endDate` **Changed** (Breaking ⚠️)
    - `payPeriod.startDate` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
* `gustoembedded.payrolls.cancel()`: `response.payPeriod` **Changed** (Breaking ⚠️)
    - `endDate` **Changed** (Breaking ⚠️)
    - `startDate` **Changed** (Breaking ⚠️)
* `gustoembedded.payrolls.list()`: `response.[].payPeriod` **Changed** (Breaking ⚠️)
    - `endDate` **Changed** (Breaking ⚠️)
    - `startDate` **Changed** (Breaking ⚠️)
* `gustoembedded.payrolls.update()`: 
  * `request.payrollUpdate.employeeCompensations[]` **Changed**
    - `customWithholdings` **Added**
    - `fixedCompensations[].breakdowns` **Added**
    - `hourlyCompensations[].breakdowns` **Added**
  * `response` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].customWithholdings` **Added**
    - `employeeCompensations[].fixedCompensations[].breakdowns` **Added**
    - `employeeCompensations[].hourlyCompensations[].breakdowns` **Added**
    - `employeeCompensations[].paidTimeOff[].approvedRequestHours` **Added**
    - `payPeriod.endDate` **Changed** (Breaking ⚠️)
    - `payPeriod.startDate` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
  * `errors[]` **Changed** (Breaking ⚠️)
    - `errors` **Removed** (Breaking ⚠️)
    - `metadata` **Removed** (Breaking ⚠️)
* `gustoembedded.payrolls.get()`: `response` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].benefits[].companyContribution` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].benefits[].employeeDeduction` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].customWithholdings` **Added**
    - `employeeCompensations[].deductions[].amount` **Changed** (Breaking ⚠️)
    - `employeeCompensations[].fixedCompensations[].breakdowns` **Added**
    - `employeeCompensations[].hourlyCompensations[].breakdowns` **Added**
    - `employeeCompensations[].paidTimeOff[].approvedRequestHours` **Added**
    - `employeeCompensations[].payAdjustments` **Added**
    - `employeeCompensations[].taxes[].amount` **Changed** (Breaking ⚠️)
    - `payPeriod.endDate` **Changed** (Breaking ⚠️)
    - `payPeriod.startDate` **Changed** (Breaking ⚠️)
* `gustoembedded.employees.createHistorical()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.employees.create()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.employees.list()`: `response.[]` **Changed** (Breaking ⚠️)
    - `companyName` **Added**
    - `jobs[].currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasuryTippedOccupationCodes` **Added**
* `gustoembedded.employees.update()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.employees.get()`: `response` **Changed** (Breaking ⚠️)
    - `additionalProperties` **Added**
    - `allHomeAddresses` **Added**
    - `companyName` **Added**
    - `currentHomeAddress` **Added**
    - `jobs[].currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasuryTippedOccupationCodes` **Added**
* `gustoembedded.jobsAndCompensations.getJobs()`: `response.[]` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.jobsAndCompensations.update()`: 
  *  `request.jobsUpdateRequestBody.treasuryTippedOccupationCodes` **Added**
  * `response` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.jobsAndCompensations.getJob()`: `response` **Changed** (Breaking ⚠️)
    - `currentCompensationUuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasuryTippedOccupationCodes` **Added**
* `gustoembedded.timeTracking.getTimeTrackingBreakPoliciesBreakPolicyUuid()`: **Added**
* `gustoembedded.earningTypes.list()`: `response.default[]` **Changed**
    - `category` **Added**
    - `includedInOvertimePay` **Added**
* `gustoembedded.taxPayments.getTaxPayment()`: **Added**
* `gustoembedded.timeTracking.getCompaniesCompanyUuidTimeTrackingBreakPolicies()`: **Added**
* `gustoembedded.timeTracking.postCompaniesCompanyUuidTimeTrackingBreakPolicies()`: **Added**
* `gustoembedded.contractors.getAddress()`:  `response.warnings` **Added**
* `gustoembedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuid()`: **Added**
* `gustoembedded.timeTracking.deleteTimeTrackingBreakPoliciesBreakPolicyUuid()`: **Added**
* `gustoembedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees()`: **Added**
* `gustoembedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees()`: **Added**
* `gustoembedded.timeTracking.getCompaniesCompanyUuidTimeTrackingOvertimePolicies()`: **Added**
* `gustoembedded.timeTracking.postCompaniesCompanyUuidTimeTrackingOvertimePolicies()`: **Added**
* `gustoembedded.timeTracking.getTimeTrackingOvertimePoliciesOvertimePolicyUuid()`: **Added**
* `gustoembedded.timeTracking.putTimeTrackingOvertimePoliciesOvertimePolicyUuid()`: **Added**
* `gustoembedded.timeTracking.deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid()`: **Added**
* `gustoembedded.contractors.updateAddress()`:  `response.warnings` **Added**
* `gustoembedded.treasuryTippedOccupationCodes.getCompaniesCompanyUuidTreasuryTippedOccupationCodes()`: **Added**
* `gustoembedded.contractorPayments.list()`: **Removed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.create()`: **Removed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.get()`: **Removed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.delete()`: **Removed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.preview()`: **Removed** (Breaking ⚠️)
* `gustoembedded.contractorPayments.getReceipt()`: **Removed** (Breaking ⚠️)
* `gustoembedded.taxFilings.getTaxFiling()`: **Added**
* `gustoembedded.contractorPayments.getV1ContractorPaymentsContractorPaymentIdPdf()`: **Removed** (Breaking ⚠️)
* `gustoembedded.companies.suspensions.suspend()`: 
  * `requestBody.leavingFor` **Changed**
    - `enum(mercury)` **Added**
    - `enum(otherPeo)` **Added**
    - `enum(ripplingPeo)` **Added**
    - `enum(sequoiaOne)` **Added**
    - `enum(toast)` **Added**
* `gustoembedded.taxRequirements.get()`: `response.requirementSets[].requirements[]` **Changed**
    - `defaultValueApplied` **Added**
    - `payrollBlocking` **Added**
* `gustoembedded.federalTaxDetails.update()`:  `error.status[403]` **Added**
* `gustoembedded.taxFilings.getTaxFilings()`: **Added**
* `gustoembedded.reverseWireTransactions.getReverseWireTransactions()`: **Added**
* `gustoembedded.payrollCancellations.getV1PayrollBatchesPayrollBatchUuid()`: **Added**
* `gustoembedded.contractorPayments.fund()`: **Removed** (Breaking ⚠️)
* `gustoembedded.reports.postV1BulkReports()`: **Added**
* `gustoembedded.timeTracking.putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees()`: **Added**
* `gustoembedded.contractors.postV1ContractorsContractorUuidRehire()`:  `error.status[422]` **Added**
* `gustoembedded.contractors.deleteV1ContractorsContractorUuidRehire()`:  `error.status[422]` **Added**
* `gustoembedded.contractors.postV1ContractorsContractorUuidTermination()`:  `error.status[422]` **Added**
* `gustoembedded.contractors.deleteV1ContractorsContractorUuidTermination()`:  `error.status[422]` **Added**
* `gustoembedded.contractors.get()`: `response` **Changed**
    - `additionalProperties` **Added**
    - `companyName` **Added**
    - `workEmail` **Added**
* `gustoembedded.contractors.update()`: 
  *  `request.contractorUpdateRequestBody.workEmail` **Added**
  *  `response.workEmail` **Added**
* `gustoembedded.contractors.list()`: `response.[]` **Changed**
    - `additionalProperties` **Added**
    - `companyName` **Added**
    - `workEmail` **Added**
* `gustoembedded.contractors.create()`: 
  *  `request.contractorCreateRequestBody.workEmail` **Added**
  *  `response.workEmail` **Added**
* `gustoembedded.contractorPaymentGroups.patchV1ContractorPaymentGroupsIdPartnerDisbursements()`: 
  * `requestBody.disbursements[].paymentMethod` **Changed**
    - `enum(correctionPayment)` **Added**
    - `enum(historicalPayment)` **Added**
* `gustoembedded.taxPayments.getTaxPayments()`: **Added**
* `gustoembedded.earningTypes.create()`: 
  * `requestBody` **Changed**
    - `category` **Added**
    - `includedInOvertimePay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `includedInOvertimePay` **Added**
* `gustoembedded.earningTypes.update()`: 
  * `requestBody` **Changed**
    - `category` **Added**
    - `includedInOvertimePay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `includedInOvertimePay` **Added**
* `gustoembedded.payrollCancellations.postV1PayrollBatches()`: **Added**
* `gustoembedded.memberPortalInvitations.deleteV1ContractorsContractorUuidMemberPortalInvitations()`: **Added**
* `gustoembedded.memberPortalInvitations.getV1ContractorsContractorUuidMemberPortalInvitations()`: **Added**
* `gustoembedded.memberPortalInvitations.postV1ContractorsContractorUuidMemberPortalInvitations()`: **Added**
* `gustoembedded.employees.getOnboardingStatus()`:  `response.blockers` **Added**
* `gustoembedded.employees.updateOnboardingStatus()`:  `response.blockers` **Added**
* `gustoembedded.memberPortalInvitations.deleteV1EmployeesEmployeeIdMemberPortalInvitations()`: **Added**
* `gustoembedded.reports.createCustom()`: `request.createReportBody` **Changed**
    - `columns[].enum(additionalEarnings)` **Added**
    - `columns[].enum(employeeStateIncomeTax)` **Added**
    - `dateFilterType` **Added**
    - `groupings` **Changed**
* `gustoembedded.payrolls.getApprovedReversals()`:  `request.xGustoApiVersion` **Changed**
* `gustoembedded.memberPortalInvitations.getV1EmployeesEmployeeIdMemberPortalInvitations()`: **Added**
* `gustoembedded.memberPortalInvitations.postV1EmployeesEmployeeIdMemberPortalInvitations()`: **Added**
* `gustoembedded.contractorPayments.fund()`: **Added**
* `gustoembedded.companies.putV1PartnerManagedCompaniesCompanyUuidDisassociate()`: **Added**
* `gustoembedded.payrolls.getReceipt()`: `request` **Changed**
    - `page` **Added**
    - `per` **Added**
* `gustoembedded.contractorPayments.getReceipt()`: **Added**
* `gustoembedded.contractorPayments.preview()`: **Added**
* `gustoembedded.payrolls.skip()`:  `error.status[409]` **Added**
* `gustoembedded.generatedDocuments.get()`: `request` **Changed**
    - `documentType.enum(printableContractorPaymentChecks)` **Added**
    - `xGustoApiVersion` **Changed**
* `gustoembedded.contractorPayments.delete()`: **Added**
* `gustoembedded.employeeAddresses.get()`:  `response.[].warnings` **Added**
* `gustoembedded.employeeAddresses.create()`:  `response.warnings` **Added**
* `gustoembedded.employeeAddresses.retrieveHomeAddress()`:  `response.warnings` **Added**
* `gustoembedded.employeeAddresses.update()`:  `response.warnings` **Added**
* `gustoembedded.locations.retrieve()`:  `response.warnings` **Added**
* `gustoembedded.locations.update()`:  `response.warnings` **Added**
* `gustoembedded.locations.get()`:  `response.[].warnings` **Added**
* `gustoembedded.locations.create()`:  `response.warnings` **Added**
* `gustoembedded.contractorPayments.get()`: **Added**
* `gustoembedded.paySchedules.create()`: 
  * `request.payScheduleCreateRequest` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
    - `workweekStartDay` **Added**
  * `response` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
    - `workweekStartDay` **Added**
* `gustoembedded.paySchedules.getPreview()`: `request` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `payScheduleUuid` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
* `gustoembedded.paySchedules.get()`: `response` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
    - `workweekStartDay` **Added**
* `gustoembedded.paySchedules.update()`: 
  * `request.payScheduleUpdateRequest` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
    - `workweekStartDay` **Added**
  * `response` **Changed**
    - `day1` **Deprecated**
    - `day2` **Deprecated**
    - `firstPayPeriodEndDay` **Added**
    - `firstPayPeriodPayDay` **Added**
    - `secondPayPeriodEndDay` **Added**
    - `secondPayPeriodPayDay` **Added**
    - `workweekStartDay` **Added**
* `gustoembedded.timeOffPolicies.addEmployees()`:  `error.status[409]` **Added**
* `gustoembedded.timeOffPolicies.removeEmployees()`:  `error.status[409]` **Added**
* `gustoembedded.contractorPayments.create()`: **Added**
* `gustoembedded.timeOffRequests.postV1CompaniesCompanyUuidTimeOffRequestsPreview()`:  `response.negativeBalanceLimitHours` **Added**
* `gustoembedded.contractorPayments.list()`: **Added**
* `gustoembedded.contractorPayments.getV1ContractorPaymentsContractorPaymentIdPdf()`: **Added**
* `gustoembedded.contractorPayments.getV1ContractorsContractorUuidPayments()`: **Added**
* `gustoembedded.contractorPaymentGroups.postV1ContractorPaymentGroupsContractorPaymentGroupUuidGeneratedDocumentsPrintableContractorPaymentChecks()`: **Added**
* `gustoembedded.reports.getV1BulkReportsRequestUuid()`: **Added**
