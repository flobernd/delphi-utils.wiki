## Features ##
* Consecutive comparisons of given fields
* Supports generic comparisons (from `System.Generics.Defaults`) and custom compare routines

## Examples ##
### Test Class ###
```pascal
type
  TTestClass = class(TObject)
  strict private
    FS: String;
    FI: Integer;
    FE: TEnum;
    FC: TDummyClass;
  public
    function CompareTo(Other: TTestClass): Integer;
    function Equals(Obj: TObject): Boolean; override;
  end;
```
### Equality Comparator ###
```pascal
function TTestClass.Equals(Obj: TObject): Boolean;
var
  O: TTestClass;
begin
  Result := false;
  if (Obj is TTestClass) then
  begin
    O := TTestClass(Obj);
    Result := TEqualityComparator.Init
      .Comparing(Self.FS, Other.FS)
      .Comparing(Self.FI, Other.FI)
      .ComparingGeneric(Self.FE, Other.FE)
      .Comparing(Self.FC, Other.FC)
      .Compare;
  end;
end;
```
### Comparator ###
```pascal
function TTestClass.CompareTo(Other: TTestClass): Integer;
begin
  Result := TComparator.Init
    .Comparing(Self.FS, Other.FS)
    .Comparing(Self.FI, Other.FI)
    .ComparingGeneric(Self.FE, Other.FE)
    .ComparingGeneric<TDummyClass>(Self.FC, Other.FC,
      function(const Left, Right: TDummyClass): Integer
      begin
        Result := Left.SomeCustomCompareFunction(Right);
      end)
    .Compare;
end;
```