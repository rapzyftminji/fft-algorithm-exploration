unit Unit2;

interface

uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants, System.Classes, Vcl.Graphics,
  Vcl.Controls, Vcl.Forms, Vcl.Dialogs, Vcl.ComCtrls, VclTee.TeeGDIPlus,
  VCLTee.TeEngine, VCLTee.Series, Vcl.ExtCtrls, VCLTee.TeeProcs, VCLTee.Chart,
  Vcl.StdCtrls, Vcl.Buttons, Math, Vcl.ToolWin;

type
  TForm2 = class(TForm)
    PageControl1: TPageControl;
    TabSheet1: TTabSheet;
    TabSheet2: TTabSheet;
    RadioGroup1: TRadioGroup;
    Button1: TButton;
    Chart1: TChart;
    Series1: TLineSeries;
    RadioGroup2: TRadioGroup;
    Button2: TButton;
    Chart2: TChart;
    Chart3: TChart;
    BitBtn1: TBitBtn;
    Button3: TButton;
    OpenDialog1: TOpenDialog;
    Chart4: TChart;
    Series4: TLineSeries;
    Chart5: TChart;
    Chart6: TChart;
    Button4: TButton;
    Chart7: TChart;
    Chart8: TChart;
    Chart9: TChart;
    StatusBar1: TStatusBar;
    ToolBar1: TToolBar;
    Chart10: TChart;
    Series11: TLineSeries;
    Series12: TLineSeries;
    Button5: TButton;
    BitBtn2: TBitBtn;
    PageControl2: TPageControl;
    TabSheet3: TTabSheet;
    TabSheet4: TTabSheet;
    Chart11: TChart;
    Chart12: TChart;
    Series14: TLineSeries;
    Series15: TLineSeries;
    Series16: TLineSeries;
    Series2: TBarSeries;
    Series3: TBarSeries;
    Series13: TLineSeries;
    Series21: TLineSeries;
    Series22: TLineSeries;
    ListBox1: TListBox;
    ListBox2: TListBox;
    ListBox3: TListBox;
    ListBox4: TListBox;
    Series5: TBarSeries;
    Series17: TBarSeries;
    Series20: TBarSeries;
    Series9: TBarSeries;
    Series19: TBarSeries;
    Series8: TBarSeries;
    Series6: TBarSeries;
    Series18: TBarSeries;
    Series7: TBarSeries;
    Series10: TBarSeries;
    procedure Button1Click(Sender: TObject);
    procedure Button2Click(Sender: TObject);
    procedure SegmentOneCycle(out CycleStartIdx: Integer);
    function FindRPeak(startIndex, endIndex: Integer): Integer;
    function GetNextPowerOf2(Value: Integer): Integer;
    procedure Button3Click(Sender: TObject);
    procedure Button4Click(Sender: TObject);
    procedure Button5Click(Sender: TObject);
    procedure CalculateSpectralMetrics(const Magnitudes: TArray<Extended>;
      fs: Integer; N_fft: Integer; out MPF, CF: Extended);
    procedure AnalyzeAndPlotSegmentFFT(const InputSignal: TArray<Extended>;
      ApplyHanning: Boolean; TargetSeries: TBarSeries; fs: Integer; out MPF, CF: Extended);
  private
    procedure CallUserFFT(Size: Integer; var InOutReal, InOutImag: array of Extended);
  public
  end;

var
  Form2: TForm2;
  fs, sample_ecg: Integer;
  Data: TextFile;
  signal, ecg_data, time_data: array [-100000..100000] of Extended;
  cycle_data, p_data, qrs_data, t_data: array [-10000..10000] of Extended;
  s_real, s_imaj: Real;
  real_fft, imaj_fft, mag_fft: array [0..15000] of Extended;
  real_dft, imaj_dft, mag_dft: array [0..15000] of Extended;
  real_cycle_fft, imaj_cycle_fft, mag_cycle_fft: array [0..15000] of Extended;
  real_p_fft, imaj_p_fft, mag_p_fft: array [0..15000] of Extended;
  real_qrs_fft, imaj_qrs_fft, mag_qrs_fft: array [0..15000] of Extended;
  real_t_fft, imaj_t_fft, mag_t_fft: array [0..15000] of Extended;
  ecg_data_rect, ecg_data_hann: array [-100000..100000] of Extended;
  cycle_length: Integer;

implementation

{$R *.dfm}

const
  MaxFFTSize = 16384;
var
  panjang_fft, N: Integer;
  xr, xi, xasalr, xasali: array[1..MaxFFTSize] of Extended;

procedure fft(t: extended);
label dua, tiga, empat;
var
  lim1, lim2, lim3, l, r, m, k, i, j: Integer;
  d: Extended;
  x1_local, x2_local, b1, b2, c1, c2, arg, sin1, cos1: Extended;
begin
  m := N;
  for k := 1 to panjang_fft do
  begin
    xr[k] := xasalr[k];
    xi[k] := xasali[k];
  end;

  lim1 := panjang_fft - 1;
  lim2 := trunc(panjang_fft / 2);
  j := 1;
  for i := 1 to lim1 do
  begin
    if i > j - 1 then
    begin
      x1_local := xr[j];
      x2_local := xi[j];
      xr[j] := xr[i];
      xi[j] := xi[i];
      xr[i] := x1_local;
      xi[i] := x2_local;
    end;
  dua:
    l := lim2;
  tiga:
    if l > j - 1 then
    begin
      goto empat;
    end;
    j := j - l;
    l := trunc(l / 2);
    goto tiga;
  empat:
    j := j + l;
  end;

  for i := 1 to m do
  begin
    lim1 := 1 shl (i - 1);
    lim2 := 1 shl (m - i);
    for l := 1 to lim2 do
    begin
      for r := 1 to lim1 do
      begin
        lim3 := (r - 1) + (l - 1) * 2 * lim1 + 1;
        b1 := xr[lim3];
        b2 := xi[lim3];
        c1 := xr[lim3 + lim1];
        c2 := xi[lim3 + lim1];

        arg := 2 * Pi * (r - 1) / (lim1 * 2);

        cos1 := cos(arg);
        sin1 := sin(arg);

        x1_local := c1 * cos1 + c2 * (-t * sin1);
        x2_local := c2 * cos1 - c1 * (-t * sin1);

        xr[lim3] := b1 + x1_local;
        xi[lim3] := b2 + x2_local;
        xr[lim3 + lim1] := b1 - x1_local;
        xi[lim3 + lim1] := b2 - x2_local;
      end;
    end;
  end;

  if t = -1.0 then
  begin
    d := panjang_fft;
    for k := 1 to panjang_fft do
    begin
      xr[k] := xr[k] / d;
      xi[k] := xi[k] / d;
    end;
  end;
end;

procedure TForm2.CallUserFFT(Size: Integer; var InOutReal, InOutImag: array of Extended);
var
  i: Integer;
begin
  panjang_fft := Size;
  N := Trunc(Log2(Size));

  for i := 0 to Size - 1 do
  begin
    xasalr[i + 1] := InOutReal[i];
    xasali[i + 1] := InOutImag[i];
  end;

  fft(1.0);

  for i := 0 to Size - 1 do
  begin
    InOutReal[i] := xr[i + 1];
    InOutImag[i] := xi[i + 1];
  end;
end;

procedure TForm2.Button1Click(Sender: TObject);
var
  sample, i: Integer;
begin
  fs := 256;
  if RadioGroup1.ItemIndex = 0 then
  begin
    sample := 512;
  end
  else if RadioGroup1.ItemIndex = 1 then
  begin
    sample := 1024;
  end
  else
  begin
    sample := 2048;
  end;

  Series1.Clear;
  for i := 0 to sample - 1 do
  begin
    signal[i] := 3 + 5 * sin(2 * pi * 0.25 * i / fs);
    Series1.AddXY(i / fs, signal[i]);
  end;
end;

function TForm2.GetNextPowerOf2(Value: Integer): Integer;
var
  PowerOf2: Integer;
begin
  PowerOf2 := 1;
  while PowerOf2 < Value do
  begin
    PowerOf2 := PowerOf2 shl 1;
  end;
  Result := PowerOf2;
end;

function TForm2.FindRPeak(startIndex, endIndex: Integer): Integer;
var
  i, rIndex: Integer;
  maxVal: Double;
begin
  startIndex := Max(0, startIndex);
  endIndex := Min(sample_ecg - 1, endIndex);

  maxVal := -1E20;
  rIndex := startIndex;

  for i := startIndex to endIndex do
  begin
    if ecg_data[i] > maxVal then
    begin
      maxVal := ecg_data[i];
      rIndex := i;
    end;
  end;

  Result := rIndex;
end;

procedure TForm2.SegmentOneCycle(out CycleStartIdx: Integer);
var
  r1, i, endIdx: Integer;
  windowBefore, windowAfter: Integer;
begin
  cycle_length := 0;
  CycleStartIdx := 0;

  r1 := FindRPeak(sample_ecg div 10, sample_ecg * 9 div 10);

  windowBefore := Round(0.3 * fs);
  windowAfter := Round(0.6 * fs);

  CycleStartIdx := Max(0, r1 - windowBefore);
  endIdx := Min(sample_ecg - 1, r1 + windowAfter);

  if CycleStartIdx <= endIdx then
  begin
    cycle_length := endIdx - CycleStartIdx + 1;
    for i := 0 to cycle_length - 1 do
    begin
      cycle_data[i] := ecg_data[CycleStartIdx + i];
    end;
  end;
end;

procedure TForm2.Button2Click(Sender: TObject);
var
  k, n, sample, half_sample: Integer;
  omega, freq, mag: Extended;
begin
  if RadioGroup1.ItemIndex = 0 then
  begin
    sample := 512;
  end
  else if RadioGroup1.ItemIndex = 1 then
  begin
    sample := 1024;
  end
  else
  begin
    sample := 2048;
  end;

  if RadioGroup2.ItemIndex = 0 then
  begin
    for k := 0 to sample - 1 do
    begin
      s_real := 0;
      s_imaj := 0;
      for n := 0 to sample - 1 do
      begin
        omega := 2 * Pi * k * n / sample;
        s_real := s_real + signal[n] * Cos(omega);
        s_imaj := s_imaj - signal[n] * Sin(omega);
      end;
      real_dft[k] := s_real;
      imaj_dft[k] := s_imaj;
    end;

    Series2.Clear;
    if sample > 0 then
    begin
      half_sample := sample div 2;
      for k := half_sample to sample - 1 do
      begin
        mag := Sqrt(Sqr(real_dft[k]) + Sqr(imaj_dft[k])) / half_sample;
        freq := (k - sample) * fs / sample;
        Series2.AddXY(freq, mag);
      end;
      for k := 1 to half_sample - 1 do
      begin
        mag := Sqrt(Sqr(real_dft[k]) + Sqr(imaj_dft[k])) / half_sample;
        freq := k * fs / sample;
        Series2.AddXY(freq, mag);
      end;
      mag := Sqrt(Sqr(real_dft[0]) + Sqr(imaj_dft[0])) / sample;
      Series2.AddXY(0, mag);
    end;
  end
  else if RadioGroup2.ItemIndex = 1 then
  begin
    for k := 0 to sample - 1 do
    begin
      real_fft[k] := signal[k];
      imaj_fft[k] := 0.0;
    end;

    CallUserFFT(sample, real_fft, imaj_fft);

    Series3.Clear;
    if sample > 0 then
    begin
      half_sample := sample div 2;
      for k := half_sample to sample - 1 do
      begin
        mag := Sqrt(Sqr(real_fft[k]) + Sqr(imaj_fft[k])) / half_sample;
        freq := (k - sample) * fs / sample;
        Series3.AddXY(freq, mag);
      end;
      for k := 1 to half_sample - 1 do
      begin
        mag := Sqrt(Sqr(real_fft[k]) + Sqr(imaj_fft[k])) / half_sample;
        freq := k * fs / sample;
        Series3.AddXY(freq, mag);
      end;
      mag := Sqrt(Sqr(real_fft[0]) + Sqr(imaj_fft[0])) / sample;
      Series3.AddXY(0, mag);
    end;
  end;
end;

procedure TForm2.Button3Click(Sender: TObject);
var
  i: Integer;
  line: string;
  columns: TArray<string>;
  oldFormatSettings: TFormatSettings;
  hanning_coeff: extended;
begin
  i := 0;
  if OpenDialog1.Execute then
  begin
    AssignFile(Data, OpenDialog1.FileName);
    Reset(Data);
    oldFormatSettings := FormatSettings;
    FormatSettings.DecimalSeparator := '.';

    while not Eof(Data) do
    begin
      ReadLn(Data, line);
      if line.Trim = '' then
      begin
        Continue;
      end;
      columns := line.Trim.Split([' ', #9], TStringSplitOptions.ExcludeEmpty);
      if Length(columns) < 2 then
      begin
        Continue;
      end;
      time_data[i] := StrToFloat(columns[0], FormatSettings);
      ecg_data[i] := StrToFloat(columns[1], FormatSettings);
      i := i + 1;
    end;
    sample_ecg := i;

    FormatSettings := oldFormatSettings;
    CloseFile(Data);
  end;

  Series4.Clear;
  for i := 0 to sample_ecg - 1 do
  begin
    Series4.AddXY(time_data[i], ecg_data[i]);
  end;

  Series11.Clear;
  Series12.Clear;
  if sample_ecg > 1 then
  begin
    for i := 0 to sample_ecg - 1 do
    begin
      ecg_data_rect[i] := ecg_data[i];
      Series11.AddXY(time_data[i], ecg_data_rect[i]);
      hanning_coeff := 0.5 - 0.5 * Cos((2 * Pi * i) / (sample_ecg - 1));
      ecg_data_hann[i] := ecg_data[i] * hanning_coeff;
      Series12.AddXY(time_data[i], ecg_data_hann[i]);
    end;
  end;
end;

procedure TForm2.Button4Click(Sender: TObject);
var
  k, cycle_start_index: Integer;
  r_peak_in_cycle_idx: Integer;
  max_in_cycle: Extended;
  p_start_idx, p_end_idx, p_len: Integer;
  qrs_start_idx, qrs_end_idx, qrs_len: Integer;
  t_start_idx, t_end_idx, t_len: Integer;
  mpf_val, cf_val: Extended;
  hanning_coeff, windowed_value: Extended;
  segmentData: TArray<Extended>;
begin
  fs := 360;
  SegmentOneCycle(cycle_start_index);

  ListBox1.Clear; ListBox2.Clear; ListBox3.Clear; ListBox4.Clear;
  Series5.Clear; Series6.Clear; Series8.Clear; Series9.Clear;
  Series13.Clear; Series14.Clear; Series15.Clear; Series16.Clear;
  Series17.Clear; Series18.Clear; Series19.Clear; Series20.Clear;
  Series21.Clear; Series22.Clear;

  ListBox1.Items.Add('Center Frequency and Mean Power Frequency (P Wave)');
  ListBox2.Items.Add('Center Frequency and Mean Power Frequency (QRS Complex)');
  ListBox3.Items.Add('Center Frequency and Mean Power Frequency (T Wave)');
  ListBox4.Items.Add('Center Frequency and Mean Power Frequency (One Cycle)');
  ListBox1.Items.Add('-------------------'); ListBox2.Items.Add('-------------------');
  ListBox3.Items.Add('-------------------'); ListBox4.Items.Add('-------------------');

  max_in_cycle := -1E20;
  r_peak_in_cycle_idx := 0;
  for k := 0 to cycle_length - 1 do
  begin
    if cycle_data[k] > max_in_cycle then
    begin
      max_in_cycle := cycle_data[k];
      r_peak_in_cycle_idx := k;
    end;
  end;

  qrs_start_idx := Max(0, r_peak_in_cycle_idx - Round(0.08 * fs));
  qrs_end_idx := Min(cycle_length - 1, r_peak_in_cycle_idx + Round(0.07 * fs));
  p_start_idx := Max(0, qrs_start_idx - Round(0.251 * fs));
  p_end_idx := Max(0, qrs_start_idx + Round(0.01 * fs));
  if p_start_idx > p_end_idx then
  begin
    p_start_idx := p_end_idx;
  end;

  t_start_idx := Min(cycle_length - 1, qrs_end_idx + Round(0.001 * fs));
  t_end_idx := Min(cycle_length - 1, t_start_idx + Round(0.5 * fs));
  if t_start_idx > t_end_idx then
  begin
    t_start_idx := t_end_idx;
  end;

  p_len := IfThen(p_end_idx >= p_start_idx, p_end_idx - p_start_idx + 1, 0);
  qrs_len := IfThen(qrs_end_idx >= qrs_start_idx, qrs_end_idx - qrs_start_idx + 1, 0);
  t_len := IfThen(t_end_idx >= t_start_idx, t_end_idx - t_start_idx + 1, 0);

  if cycle_length > 1 then
  begin
    SetLength(segmentData, cycle_length);
    for k := 0 to cycle_length - 1 do
    begin
      segmentData[k] := cycle_data[k];
    end;

    AnalyzeAndPlotSegmentFFT(segmentData, False, Series5, fs, mpf_val, cf_val);
    ListBox4.Items.Add(Format('Raw/Rectangular -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));

    AnalyzeAndPlotSegmentFFT(segmentData, True, Series17, fs, mpf_val, cf_val);
    ListBox4.Items.Add(Format('Hanning -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));
  end;

  if p_len > 1 then
  begin
    SetLength(segmentData, p_len);
    for k := 0 to p_len - 1 do
    begin
      segmentData[k] := cycle_data[p_start_idx + k];
    end;

    AnalyzeAndPlotSegmentFFT(segmentData, False, Series6, fs, mpf_val, cf_val);
    ListBox1.Items.Add(Format('Raw/Rectangular -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));

    AnalyzeAndPlotSegmentFFT(segmentData, True, Series18, fs, mpf_val, cf_val);
    ListBox1.Items.Add(Format('Hanning -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));
  end;

  if qrs_len > 1 then
  begin
    SetLength(segmentData, qrs_len);
    for k := 0 to qrs_len - 1 do
    begin
      segmentData[k] := cycle_data[qrs_start_idx + k];
    end;

    AnalyzeAndPlotSegmentFFT(segmentData, False, Series8, fs, mpf_val, cf_val);
    ListBox2.Items.Add(Format('Raw/Rectangular -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));

    AnalyzeAndPlotSegmentFFT(segmentData, True, Series20, fs, mpf_val, cf_val);
    ListBox2.Items.Add(Format('Hanning -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));
  end;

  if t_len > 1 then
  begin
    SetLength(segmentData, t_len);
    for k := 0 to t_len - 1 do
    begin
      segmentData[k] := cycle_data[t_start_idx + k];
    end;

    AnalyzeAndPlotSegmentFFT(segmentData, False, Series9, fs, mpf_val, cf_val);
    ListBox3.Items.Add(Format('Raw/Rectangular -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));

    AnalyzeAndPlotSegmentFFT(segmentData, True, Series19, fs, mpf_val, cf_val);
    ListBox3.Items.Add(Format('Hanning -> MPF: %.2f Hz, CF: %.2f Hz', [mpf_val, cf_val]));
  end;

  if p_len > 0 then
  begin
    for k := 0 to p_len - 1 do
    begin
      Series14.AddXY(time_data[cycle_start_index + p_start_idx + k], cycle_data[p_start_idx + k]);
      hanning_coeff := IfThen(p_len > 1, 0.5 - 0.5 * Cos((2 * Pi * k) / (p_len - 1)), 1.0);
      windowed_value := cycle_data[p_start_idx + k] * hanning_coeff;
      Series13.AddXY(time_data[cycle_start_index + p_start_idx + k], windowed_value);
    end;
  end;

  if qrs_len > 0 then
  begin
    for k := 0 to qrs_len - 1 do
    begin
      Series15.AddXY(time_data[cycle_start_index + qrs_start_idx + k], cycle_data[qrs_start_idx + k]);
      hanning_coeff := IfThen(qrs_len > 1, 0.5 - 0.5 * Cos((2 * Pi * k) / (qrs_len - 1)), 1.0);
      windowed_value := cycle_data[qrs_start_idx + k] * hanning_coeff;
      Series21.AddXY(time_data[cycle_start_index + qrs_start_idx + k], windowed_value);
    end;
  end;

  if t_len > 0 then
  begin
    for k := 0 to t_len - 1 do
    begin
      Series16.AddXY(time_data[cycle_start_index + t_start_idx + k], cycle_data[t_start_idx + k]);
      hanning_coeff := IfThen(t_len > 1, 0.5 - 0.5 * Cos((2 * Pi * k) / (t_len - 1)), 1.0);
      windowed_value := cycle_data[t_start_idx + k] * hanning_coeff;
      Series22.AddXY(time_data[cycle_start_index + t_start_idx + k], windowed_value);
    end;
  end;
end;

procedure TForm2.AnalyzeAndPlotSegmentFFT(const InputSignal: TArray<Extended>;
  ApplyHanning: Boolean; TargetSeries: TBarSeries; fs: Integer; out MPF, CF: Extended);
var
  i, signalLength, fftSize, half_fftSize: Integer;
  mag, freq, hanning_coeff: Extended;
  real_fft, imaj_fft, mag_fft_for_metrics: TArray<Extended>;
begin
  MPF := 0.0;
  CF := 0.0;

  signalLength := Length(InputSignal);

  fftSize := GetNextPowerOf2(signalLength);
  half_fftSize := fftSize div 2;
  SetLength(real_fft, fftSize);
  SetLength(imaj_fft, fftSize);

  for i := 0 to signalLength - 1 do
  begin
    if ApplyHanning then
    begin
      hanning_coeff := 0.5 - 0.5 * Cos((2 * Pi * i) / (signalLength - 1));
      real_fft[i] := InputSignal[i] * hanning_coeff;
    end
    else
    begin
      real_fft[i] := InputSignal[i];
    end;
    imaj_fft[i] := 0.0;
  end;

  for i := signalLength to fftSize - 1 do
  begin
    real_fft[i] := 0.0;
    imaj_fft[i] := 0.0;
  end;

  CallUserFFT(fftSize, real_fft, imaj_fft);

  SetLength(mag_fft_for_metrics, fftSize);
  for i := 0 to fftSize - 1 do
  begin
    mag_fft_for_metrics[i] := Sqrt(Sqr(real_fft[i]) + Sqr(imaj_fft[i]));
  end;
  CalculateSpectralMetrics(mag_fft_for_metrics, fs, fftSize, MPF, CF);

  TargetSeries.Clear;

  for i := half_fftSize to fftSize - 1 do
  begin
    mag := Sqrt(Sqr(real_fft[i]) + Sqr(imaj_fft[i]));
    freq := (i - fftSize) * fs / fftSize;
    TargetSeries.AddXY(freq, mag);
  end;

  for i := 1 to half_fftSize - 1 do
  begin
    mag := Sqrt(Sqr(real_fft[i]) + Sqr(imaj_fft[i]));
    freq := i * fs / fftSize;
    TargetSeries.AddXY(freq, mag);
  end;

  mag := Sqrt(Sqr(real_fft[0]) + Sqr(imaj_fft[0]));
  TargetSeries.AddXY(0, mag);
end;

procedure TForm2.Button5Click(Sender: TObject);
var
  dummy_start_index, k: Integer;
  mpf_val, cf_val: Extended;
  segmentData: TArray<Extended>;
begin
  fs := 360;
  SegmentOneCycle(dummy_start_index);

  SetLength(segmentData, cycle_length);
  for k := 0 to cycle_length - 1 do
  begin
    segmentData[k] := cycle_data[k];
  end;

  AnalyzeAndPlotSegmentFFT(segmentData, False, Series7, fs, mpf_val, cf_val);
  AnalyzeAndPlotSegmentFFT(segmentData, True, Series10, fs, mpf_val, cf_val);

  ShowMessage('Full cycle FFT analysis complete.');
end;

procedure TForm2.CalculateSpectralMetrics(const Magnitudes: TArray<Extended>;
  fs: Integer; N_fft: Integer; out MPF, CF: Extended);
var
  i: Integer;
  TotalPower, SumOfFreqPower, AccumulatedPower, TargetPower: Extended;
  Power: array of Extended;
  freq, f_prev, f_curr, acc_power_prev, power_needed, fraction: Extended;
  half_N: Integer;
begin
  MPF := 0;
  CF := 0;

  half_N := N_fft div 2;

  SetLength(Power, half_N);
  for i := 0 to half_N - 1 do
  begin
    Power[i] := Sqr(Magnitudes[i]);
  end;

  Power[0] := 0;

  TotalPower := 0;
  for i := 1 to half_N - 1 do
  begin
    TotalPower := TotalPower + Power[i];
  end;

  SumOfFreqPower := 0;
  for i := 1 to half_N - 1 do
  begin
    freq := i * fs / N_fft;
    SumOfFreqPower := SumOfFreqPower + (freq * Power[i]);
  end;
  MPF := SumOfFreqPower / TotalPower;

  TargetPower := TotalPower / 2.0;
  AccumulatedPower := 0;
  for i := 1 to half_N - 1 do
  begin
    AccumulatedPower := AccumulatedPower + Power[i];
    if AccumulatedPower >= TargetPower then
    begin
      f_curr := i * fs / N_fft;
      f_prev := (i - 1) * fs / N_fft;
      acc_power_prev := AccumulatedPower - Power[i];
      power_needed := TargetPower - acc_power_prev;

      if Power[i] > 0 then
      begin
        fraction := power_needed / Power[i];
        CF := f_prev + fraction * (f_curr - f_prev);
      end
      else
      begin
        CF := f_prev;
      end;
      Break;
    end;
  end;
end;

end.
