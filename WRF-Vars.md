# Here are all the variables with their provided descriptions I've found in our WRF (there are probably more I couldn't find). Whether or not they work is a different story. 

XLAT - LATITUDE, SOUTH IS NEGATIVE  

XLONG - LONGITUDE, WEST IS NEGATIVE  

LU_INDEX - LAND USE CATEGORY  

ZNU - eta values on half (mass) levels  

ZNW - eta values on full (w) levels  

ZS - DEPTHS OF CENTERS OF SOIL LAYERS  

DZS - THICKNESSES OF SOIL LAYERS  

VAR_SSO - variance of subgrid-scale orography  

BATHYMETRY_FLAG - Flag for bathymetry in the global attributes for metgrid data  

U - x-wind component  

V - y-wind component  

W - z-wind component  

PH - perturbation geopotential  

PHB - base-state geopotential  

T - perturbation potential temperature theta-t0  

THM - either 1) pert moist pot temp=(1+Rv/Rd Qv)*(theta)-T0, or 2) pert dry pot temp=t  

MU - perturbation dry air mass in column  

MUB - base state dry air mass in column  

NEST_POS - -  

P - perturbation pressure  

PB - BASE STATE PRESSURE  

THIS_IS_AN_IDEAL_RUN - T/F flag: this is an ARW ideal simulation  

P_HYD - hydrostatic pressure  

Q2 - QV at 2 M  

T2 - TEMP at 2 M  

TH2 - POT TEMP at 2 M  

PSFC - SFC PRESSURE  

U10 - U at 10 M  

V10 - V at 10 M  

RESM - TIME WEIGHT CONSTANT FOR SMALL STEPS  

ZETATOP - ZETA AT MODEL TOP  

ITIMESTEP -  

XTIME - minutes since 2025-03-13 21:00:00  

QVAPOR - Water vapor mixing ratio  

QCLOUD - Cloud water mixing ratio  

QRAIN - Rain water mixing ratio  

QICE - Ice mixing ratio  

QSNOW - Snow mixing ratio  

QGRAUP - Graupel mixing ratio  

QNICE - Ice Number concentration  

QNRAIN - Rain Number concentration  

SHDMAX - ANNUAL MAX VEG FRACTION  

SHDMIN - ANNUAL MIN VEG FRACTION  

SNOALB - ANNUAL MAX SNOW ALBEDO IN FRACTION  

TSLB - SOIL TEMPERATURE  

SMOIS - SOIL MOISTURE  

SH2O - SOIL LIQUID WATER  

SMCREL - RELATIVE SOIL MOISTURE  

SEAICE - SEA ICE FLAG  

SFROFF - SURFACE RUNOFF  

UDROFF - UNDERGROUND RUNOFF  

IVGTYP - DOMINANT VEGETATION CATEGORY  

ISLTYP - DOMINANT SOIL CATEGORY  

VEGFRA - VEGETATION FRACTION  

SNOW - SNOW WATER EQUIVALENT  

SNOWH - PHYSICAL SNOW DEPTH  

SSTSK - SKIN SEA SURFACE TEMPERATURE  

WATER_DEPTH - global water depth  

LAI - LEAF AREA INDEX  

U10E - Special U at 10 M from MYJSFC  

V10E - Special V at 10 M from MYJSFC  

NUPDRAFT - Number of updrafts per grid cell  

KTOP_PLUME - k-level of highest penetrating plume  

MAXMF - Maximum mass-flux (neg: all dry, pos: moist)  

VAR - STANDARD DEVIATION OF SUBGRID-SCALE OROGRAPHY  

CON - OROGRAPHIC CONVEXITY  

TKE_PBL - TKE from PBL  

EL_PBL - Length scale from PBL  

SINALPHA - Local sine of map rotation  

HGT - Terrain Height  

TSK - SURFACE SKIN TEMPERATURE  

P_TOP - PRESSURE TOP OF THE MODEL  

GOT_VAR_SSO - whether VAR_SSO was included in WPS output (beginning V3.4)  

T00 - BASE STATE TEMPERATURE  

P00 - BASE STATE PRESSURE  

TLP - BASE STATE LAPSE RATE  

TISO - TEMP AT WHICH THE BASE T TURNS CONST  

TLP_STRAT - BASE STATE LAPSE RATE (DT/D(LN(P)) IN STRATOSPHERE  

P_STRAT - BASE STATE PRESSURE AT BOTTOM OF STRATOSPHERE  

MAX_MSFTX - Max map factor in domain  

MAX_MSFTY - Max map factor in domain  

RAINC - ACCUMULATED TOTAL CUMULUS PRECIPITATION  

RAINSH - ACCUMULATED SHALLOW CUMULUS PRECIPITATION  

RAINNC - ACCUMULATED TOTAL GRID SCALE PRECIPITATION  

SNOWNC - ACCUMULATED TOTAL GRID SCALE SNOW AND ICE  

GRAUPELNC - ACCUMULATED TOTAL GRID SCALE GRAUPEL  

HAILNC - ACCUMULATED TOTAL GRID SCALE HAIL  

CLDFRA - CLOUD FRACTION  

SWUPB - INSTANTANEOUS UPWELLING SHORTWAVE FLUX AT BOTTOM  

SWDNB - INSTANTANEOUS DOWNWELLING SHORTWAVE FLUX AT BOTTOM  

OLR - TOA OUTGOING LONG WAVE  

XLAT_U - LATITUDE, SOUTH IS NEGATIVE  

XLONG_U - LONGITUDE, WEST IS NEGATIVE  

XLAT_V - LATITUDE, SOUTH IS NEGATIVE  

XLONG_V - LONGITUDE, WEST IS NEGATIVE  

ALBEDO - ALBEDO  

CLAT - COMPUTATIONAL GRID LATITUDE, SOUTH IS NEGATIVE  

ALBBCK - BACKGROUND ALBEDO  

EMISS - SURFACE EMISSIVITY  

NOAHRES - RESIDUAL OF THE NOAH SURFACE ENERGY BUDGET  

TMN - SOIL TEMPERATURE AT LOWER BOUNDARY  

XLAND - LAND MASK (1 FOR LAND, 2 FOR WATER)  

UST - U* IN SIMILARITY THEORY  

PBLH - PBL HEIGHT  

QFX - UPWARD MOISTURE FLUX AT THE SURFACE  

LH - LATENT HEAT FLUX AT THE SURFACE  

SNOWC - FLAG INDICATING SNOW COVERAGE (1 FOR SNOW COVER)  

SR - fraction of frozen precipitation  

SAVE_TOPO_FROM_REAL - 1=original topo from real/0=topo modified by WRF  

WSPD10MAX - WIND SPD MAX 10 M  

W_UP_MAX - MAX Z-WIND UPDRAFT  

W_DN_MAX - MAX Z-WIND DOWNDRAFT  

UP_HELI_MAX - MAX UPDRAFT HELICITY  

W_MEAN - HOURLY MEAN Z-WIND  

ISEEDARR_SPPT - Array to hold seed for restart, SPPT  

ISEEDARR_SKEBS - Array to hold seed for restart, SKEBS  

ISEEDARR_RAND_PERTURB - Array to hold seed for restart, RAND_PERT  

ISEEDARRAY_SPP_CONV - Array to hold seed for restart, RAND_PERT2  

ISEEDARRAY_SPP_PBL - Array to hold seed for restart, RAND_PERT3  

ISEEDARRAY_SPP_LSM - Array to hold seed for restart, RAND_PERT4  

TCOLI_MAX - MAX TOTAL COLUMN INTEGRATED ICE  

REFD_COM - DERIVED COMPOSITE RADAR REFL  

REFD - DERIVED RADAR REFL  

ECHOTOP - ECHO TOP HEIGHT FROM Ze  

AFWA_MSLP - AFWA Diagnostic: Mean sea level pressure  

AFWA_TOTPRECIP - AFWA Diagnostic: Total simulation precip  

AFWA_CAPE - AFWA Diagnostic: Convective Avail Pot Energy  

AFWA_CIN - AFWA Diagnostic: Convective Inhibition  

AFWA_CAPE_MU - AFWA Diagnostic: Most unstable CAPE 0-180mb  

AFWA_CIN_MU - AFWA Diagnostic: Most unstable CIN 0-180mb  

AFWA_ZLFC - AFWA Diagnostic: Level of Free Convection  

AFWA_PLFC - AFWA Diagnostic: Pressure of LFC  

AFWA_LIDX - AFWA Diagnostic: Surface Lifted Index  

AFWA_PWAT - AFWA Diagnostic: Precipitable Water  

AFWA_HAIL - AFWA Diagnostic: Hail Diameter (Weibull)  

AFWA_LLWS - AFWA Diagnostic: 0-2000 ft wind shear  

AFWA_TORNADO - AFWA Diagnostic: Tornado wind speed (Weibull)  

C2F - full levels, c2f = (1-c1f)*(p0-pt)  

PCB - base state dry air mass in column  

PC - perturbation dry air mass in column  

LANDMASK - LAND MASK (1 FOR LAND, 0 FOR WATER)  

LAKEMASK - LAKE MASK (1 FOR LAKE, 0 FOR NON-LAKE)  

SST - SEA SURFACE TEMPERATURE  

SST_INPUT - SEA SURFACE TEMPERATURE FROM WRFLOWINPUT FILE  
