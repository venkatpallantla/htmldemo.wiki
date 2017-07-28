<ng-template #content let-c="close" let-d="dismiss">
	<div class="modal-header pt-2 pb-2 pl-1 bg-faded">
		<h6 class="modal-title">Review and Approve</h6>
		<button type="button" class="close" aria-label="Close" (click)="d('Cross click')">
			<span aria-hidden="true">&times;</span>
		</button>
	</div>
	<div class="modal-body">
		<div class="container-fluid">
			<div class="row col-md-12">
				<div class="row col-md-12">
					<div class="text-left col-md-9">
						<h3><strong>Review and approve payroll</strong></h3>
					</div>
					<div class="text-right col-md-3">
						<abbr title="help" class="text-danger d-block"><u>Help</u></abbr>
						<span class="text-primary">Hide Alert</span>
					</div>
				</div>
				<div class="row col-md-12 ml-2" style="border: 1px dotted Red">
					<span class="col-md-12 glyphicon glyphicon-warning-sign text-left float-left pt-2">validate message</span><br />
					<span class="col-md-12 text-left float-left pl-5">validate message validate message validate message </span><br />
					<span class="col-md-12 text-left float-left pl-5 pb-3">validate message validate message validate message validate message</span> <br />
				</div>
				<div class="col-md-12 text-right">
					<button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Labor Distribution Report</button>
					<button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Delivery Instructions</button>
					<button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Payroll Register</button>
					<button type="button" class="btn btn-secondary mx-2 btn-sm mt-2 mb-2">Print Page</button>
				</div>
				<div class="col-md-12 my-1 float-left">
					<span><strong><u>Preview Summary</u></strong></span>
				</div>
				<div class="d-flex justify-content-between col-md-12 pxy-1">
					<div class="d-flex-column col-md-4">
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Pay Frequency</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular (semi Monthly)</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Check Date</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">07/17/2017</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Pay Period</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">07/17/2017</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Status</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Saved</span>
							</div>
						</div>
					</div>
					<div class="d-flex-column col-md-4">
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Employee Paid</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular pay frequency</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left ">
							<label class="col-md-6 float-left text-left">Contractor Paid</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">0</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Total Personal in Payroll</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">72</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Check Delivery Date</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">7/6/2017</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Direct Deposit Date</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">7/6/2017</span>
							</div>
						</div>
					</div>
					<div class="d-flex-column col-md-4">
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Total Regular checks</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">$0.00</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Total Net Pay Direct Deposit</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">0</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Total Personal in Payroll</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular pay frequency</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Check Dilevery Date </label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">07/17/2017</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Direct Dilevery Date </label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular pay frequency</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left bg-faded">
							<label class="col-md-6 float-left text-left">Total Personal in payroll</label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular pay frequency</span>
							</div>
						</div>
						<div class="col-md-12 float-left text-left">
							<label class="col-md-6 float-left text-left">Check Dilevery Date </label>
							<div class="col-md-6 float-right text-right">
								<span class="text-right">Regular pay frequency</span>
							</div>
						</div>
					</div>
				</div>
				<div class="col-md-12 f text-right my-1">
					<button type="button" class="btn btn-secondary mx-2 btn-sm mt-2 mb-2">Make Changes</button>
					<button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">Approve and Submit</button>
				</div>
				<div class="card-block text-center ml-2 mr-3 mb-1 py-2 bg-faded">
					<span><strong>Pay Detail-Employees </strong></span>
				</div>
				<table class="table table-bordered col-md-12 my-1 ml-2">
					<!-- table class .table-striped -->
					<thead>
						<tr>
							<th class="bg-faded card-text" *ngFor="let tableHeader of tableHeaders">
								{{tableHeader}}
							</th>
						</tr>
					</thead>
					<tbody>
						<tr>
							<td *ngFor="let x of tableData">
								{{x}}
							</td>
						</tr>
					</tbody>
				</table>
				<div class="card-block text-center ml-2 mr-3 mb-1 py-2 bg-faded">
					<span><strong>Pay Detail-Contrctor</strong></span>
				</div>
				<table class="table table-bordered col-md-12 my-1 ml-2">
					<thead>
						<tr>
							<th class="bg-faded" *ngFor="let tableHeader of tableHeaders">
								{{tableHeader}}
							</th>
						</tr>
					</thead>
					<tbody>
						<tr>
							<td *ngFor="let x of tableData">
								{{x}}
							</td>
						</tr>
					</tbody>
				</table>
				<div class="col-md-12 my-1">
					<label><u>Memo</u></label>
					<input type="text" class="form-control">
				</div>
				<div class="col-md-12 text-right my-1">
					<button type="button" class="btn btn-secondary mx-2 btn-sm mt-2 mb-2">Make Changes</button>
					<button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">Approve and Submit</button>
				</div>
			</div>
		</div>
	</div>
	<div class="modal-footer">
	</div>
</ng-template>

<button class="btn btn-default btn-sm" (click)="open(content)">Preview Payroll</button>