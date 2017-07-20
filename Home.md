<ng-template #content let-c="close" let-d="dismiss" class="modalwidth" data-backdrop="static" >
  <div class="modal-header">
    <h6 class="modal-title">Review and Approve</h6>
    <button type="button" class="close" aria-label="Close" (click)="d('Cross click')">
      <span aria-hidden="true">&times;</span>
    </button>
  </div>
  <div class="modal-body">
      <div class="row col-md-12" >
          <div class="form-group col-md-12">
              <div class="col-md-11 float-left" style="text-align:left;">
                  <h6>Review and Approve Payroll</h6>
              </div>
              <div class="col-md-1 float-left">
                  <a href="#" class="ahelp">Help</a>
                  <a href="#" class="ahide">Hide Help</a>
              </div>
          </div>

          <div class="row col-md-12 validatemsg">
              <span class="clearfix  col-md-12 text-left float-left"  >validate message</span><br />
              <span class="clearfix col-md-12 text-left float-left">validate message validate message validate message </span><br />
              <span class="clearfix col-md-12 text-left float-left">validate message validate message validate message validate message</span> <br />
          </div>

    
              <div class="col-md-12 text-right" >
                  <button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Labor Distribution Report</button>
                  <button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Delivery Instructions</button>
                  <button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2">View Payroll Register</button>
                  <button type="button" class="btn btn-secondary mx-2 btn-sm mt-2 mb-2">Print Page</button>
              </div>
        

          <div class="row col-md-12">
              <div class="col-md-4">
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Pay Frequency</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="fontnormal" for="">Regular (Semi Monthly)</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left"  for="">Check Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/17/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Pay Period</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/1/2017m - 7/14/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Status</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">Saved</span>
                      </div>
                  </div>
              </div>
              <div class="col-md-4">
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Employee Paid</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">72</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Contractors Paid</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">0</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Total Persoanl in Payroll</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">72</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Check Delivery Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/6/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Direct Deposite Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/17/2017</span>
                      </div>
                  </div>
              </div>
              <div class="col-md-4">
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Totak Regular Checks</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">$0.00</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Total Net Pay Direct Deposite</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">0</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Total Persoanl in Payroll</label>
                      <div class="col-md-6 float-left text-right">
                          <label class="text-right fontnormal" for="">72</label>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Check Delivery Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/6/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Direct Deposite Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/17/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Total Persoanl in Payroll</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">72</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Check Delivery Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal" for="">7/6/2017</span>
                      </div>
                  </div>
                  <div class="form-group col-md-12 float-left">
                      <label class="col-md-6 float-left text-left" for="">Direct Deposite Date</label>
                      <div class="col-md-6 float-left text-right">
                          <span class="text-right fontnormal " for="">7/17/2017</span>
                      </div>
                  </div>
              </div>
          </div>
          <div class="col-md-12 text-right">
              <button type="button" class="btn btn-secondary mx-2 btn-sm mt-2 mb-2">Make Changes</button>
              <button type="button" class="btn btn-secondary mr-2 btn-sm mt-2 mb-2" >Approve and Submit</button>
          </div>

      </div>
  </div>
  <div class="modal-footer">
    <button type="button" class="btn btn-secondary" (click)="c('Close click')">Close</button>
  </div>
</ng-template>

<button class="btn btn-lg btn-outline-primary" (click)="open(content)">Launch demo modal</button>




TS file




import {Component, ViewEncapsulation} from '@angular/core';

import {NgbModal, ModalDismissReasons} from '@ng-bootstrap/ng-bootstrap';

@Component({
  selector: 'ngbd-modal-customclass',
  templateUrl: 'src/modal-customclass.html',
  encapsulation: ViewEncapsulation.None,
  styles: [`
    .dark-modal .modal-content {
      background-color: white;
      color: #000;
    }
    .dark-modal .close {
      color: #000;   
    }
  `]
})
export class NgbdModalCustomclass {
  closeResult: string;
  
  constructor(private modalService: NgbModal) {}

  open(content) {
    this.modalService.open(content, { windowClass: 'dark-modal' });
  }

}

CSS
.modal-dialog {
   width : 90%;
   max-width : 100%;
    margin: 30px auto;
}
.ahelp{
    text-decoration:underline; color :red; font-weight:bold; font-size:12px; display:block;
    text-align:right;
}
.ahide{
    text-decoration:underline; color :cornflowerblue; font-size:9px; text-align:right;display:block;
}
.validatemsg{
    border:1px solid #e5e5e5; padding:8px; margin:3px;
}
.span{
    display:block;
}

.px-2 {
  padding-left: ($spacer-x * .5) !important;
  padding-right: ($spacer-x * .5) !important;
}
.fontnormal{
    font-size : 13px;
    font-family:-apple-system,system-ui,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
}