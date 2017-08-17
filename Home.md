<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title></title>
    <script src="https://code.jquery.com/jquery-3.2.1.min.js" crossorigin="anonymous"></script>
    <!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    <style>
        @media only screen and (max-width: 300px) {
            .replaced {
                display: inline-block;
                width: 250px;
                white-space: nowrap;
                overflow: hidden !important;
                text-overflow: ellipsis;
            }
            .replacedspan {
                display: inline-block;
                width: 200px;
                white-space: nowrap;
                overflow: hidden !important;
                text-overflow: ellipsis;
            }

           
        }

            .fontnormal {
                font-weight: normal;
            }

            .previewtable-section tr:nth-of-type(even) {
                background: #e5e5e5;
            }

            @media only screen and (max-width :400px){

                .previewtable-section td:nth-of-type(1):before {
                    content: "Name";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(2):before {
                    content: "Pay Group/Period";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(3):before {
                    content: "Hours";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(4):before {
                    content: "Earnings";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(5):before {
                    content: "Deductions";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(6):before {
                    content: "Employee Taxes";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(7):before {
                    content: "Employer Taxes";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(8):before {
                    content: "Direct Deposit (net)";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }

                .previewtable-section td:nth-of-type(9):before {
                    content: "Checks (net)";
                    font-weight: bold;
                    display: inline-block;
                    width: 50px;
                    white-space: nowrap;
                    overflow: hidden !important;
                    text-overflow: ellipsis;
                }
            }

            @media only screen and (max-width: 767px) {


                .previewtable-section td {
                    display: block;
                    padding-left: 50% !important;
                    position: relative;
                    right: 0px;
                }


                    .previewtable-section td:before {
                        /* Now like a table header */
                        position: absolute;
                        /* Top/left values mimic padding */
                        top: 6px;
                        left: 6px;
                        width: 45%;
                        padding-right: 10px;
                        white-space: nowrap;
                    }



                    .previewtable-section td:nth-of-type(1):before {
                        content: "Name";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(2):before {
                        content: "Pay Group/Period";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(3):before {
                        content: "Hours";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(4):before {
                        content: "Earnings";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(5):before {
                        content: "Deductions";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(6):before {
                        content: "Employee Taxes";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(7):before {
                        content: "Employer Taxes";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(8):before {
                        content: "Direct Deposit (net)";
                        font-weight: bold;
                    }

                    .previewtable-section td:nth-of-type(9):before {
                        content: "Checks (net)";
                        font-weight: bold;
                    }



                .previewtable-section th {
                    display: none;
                }
            } 
    </style>
</head>
<body>


    <div class="form-horizontal" style="float:left;">

        <div class="row col-sm-12" style="text-align:right; padding:10px;">
            <div class="form-group">
                <div class="col-md-10" style="text-align:left;">
                    <h4 class="replaced">Review and Approve Payroll</h4>
                </div>
                <div class="col-md-2">
                    <a href="#" style="text-decoration:underline; color :red; font-weight:bold; font-size:12px;">Help</a><br />
                    <a href="#" style="text-decoration:underline; color :cornflowerblue; font-size:9px;">Hide Help</a>
                </div>
            </div>
        </div>
        <div class="row col-sm-12" style="border:1px solid #e5e5e5; padding:8px; margin:3px;">
            <span class="replacedspan">validate message</span><br />
            <span class="replacedspan">validate message dfgdfgdfgdfgdfgdfgdfgdfg fdgdfgd</span><br />
            <span class="replacedspan">validate message fdgdfgfdgdfgfdgdfgdfgdfgd</span>
        </div>
        <div class="row col-sm-12" style="padding:10px; margin:3px; text-align:right;">
            <button type="button" class="btn btn-default">View Labor Distribution Report</button>
            <button type="button" class="btn btn-default">View Delivery Instructions</button>
            <button type="button" class="btn btn-default">View Payroll Register</button>
            <button type="button" class="btn btn-default">Print Page</button>
        </div>
        <div class="row col-sm-12">
            <div class="col-sm-4">
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Pay Frequency</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">Regular (Semi Monthly)</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Check Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Pay Period</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/1/2017 - 7/14/2017</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Status</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">Saved</label></td>
                        </tr>
                    </table>
                </div>
            </div>
            <div class="col-sm-4">
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Employee Paid</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">72</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Contractors Paid</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">0</label></td>
                        </tr>
                    </table>

                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Total Persoanl in Payroll</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">72</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Check Delivery Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Direct Deposite Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
            </div>
            <div class="col-sm-4">
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Total Regular Checks</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">$0.00</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Total Net Pay Direct Deposite</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">0</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Total Persoanl in Payroll</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">72</label></td>
                        </tr>
                    </table>

                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Check Delivery Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>

                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Direct Deposite Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Total Persoanl in Payroll</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">17</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Check Delivery Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
                <div class="form-group">
                    <table class="col-md-12">
                        <tr>
                            <th scope="col" class="col-md-6">Direct Deposite Date</th>
                            <td scope="row" class="col-md-6 text-right"><label class="fontnormal" for="">7/17/2017</label></td>
                        </tr>
                    </table>
                </div>
            </div>
        </div>
        <div class="row col-sm-12" style="padding:10px; margin:3px; text-align:right;">
            <button type="button" class="btn btn-default">Make Changes</button>
            <button type="button" class="btn btn-default">Approve and Submit</button>
        </div>

    </div>

   <div class="clearfix form-group col-sm-12">
       <table class="previewtable-section table table-border">
           <thead>
               <tr>
                   <th class="replaced">Name</th>
                   <th class="replaced">Pay Group/Period</th>
                   <th class="replaced">Hours</th>
                   <th class="replaced">Earnings</th>
                   <th class="replaced">Deductions</th>
                   <th class="replaced">Employee Taxes</th>
                   <th class="replaced">Employer Taxes</th>
                   <th class="replaced">Direct Deplosit  (net)</th>
                   <th class="replaced">Check (net)</th>
                  
               </tr>
           </thead>
           <tbody>
               <tr>
                   <td>James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>                   
               </tr>
               <tr>
                   <td >James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>
               </tr>
               <tr>
                   <td >James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>
               </tr>
               <tr>
                   <td >James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>
               </tr>
               <tr>
                   <td >James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>
               </tr>
               <tr>
                   <td >James</td>
                   <td >Semi Monthly</td>
                   <td >9.00</td>
                   <td >$173.00</td>
                   <td >$58.43</td>
                   <td >$88.03</td>
                   <td >$38.47</td>
                   <td >$58.43</td>
                   <td >$3.1</td>
               </tr>
           </tbody>
       </table>
   
   
   
   </div>





</body>
</html>